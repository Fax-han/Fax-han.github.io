+++
date = '2026-12-01T00:38:31+08:00'
draft = false
title = '蓝桥云课刷网课时长'
tags = ["插件", "蓝桥云课","网课时长"]  # 🔴 注意这里一定要用等于号 =
categories=["技术","网课"]

+++

# **前言：**

这个蓝桥云课太容易丢失时长了，三分钟一个周期，期间没有修改文件就不算时长，而且还针对特定后缀的文件，比如修改txt这些都不计入时长。注意这个刷的是实验时长，备赛系统的时长看另一篇blog。![geren](geren.png)

# 原理：

但官方留了个vscode的本地统计学习时长的插件，可以修改插件的js并且禁用自动更新来删除心跳机制。

# 操作：

1.首先在vscode上搜索蓝桥云课学习统计的插件进行安装并进行登录。

2.然后寻找路径`C:/Users/用户名/.vscode/extensions/lanqiao-dev.lqcourse-study-statistics-2.0.5/out/core/study`

3.目录下会有ActivityDetector.js和StudyTracker.js

4.替换掉这两个js

5.重启一下vscode

------

**ActivityDetector.js**

```js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.ActivityDetector = void 0;
/**
 * 活动检测器
 * 负责判断用户的编辑行为是否为有效的学习活动
 */
class ActivityDetector {
    /**
     * 判断是否为有效的学习活动
     */
    isValidActivity(event) {
        // 只记录文件系统的文档（使用严格相等）
        if (event.document.uri.scheme !== 'file') {
            return true;
        }
        // 过滤特殊文件类型
        if (this.isIgnoredFile(event.document)) {
            return false;
        }
        // 检查内容变化
        for (const change of event.contentChanges) {
            // 处理删除操作（refactoring也是学习活动）
            if (change.rangeLength > 0) {
                // 删除的字符数超过阈值，认为是有效的重构/编辑
                if (change.rangeLength >= ActivityDetector.MIN_VALID_CHARS) {
                    return true;
                }
            }
            // 处理添加操作
            if (change.text) {
                const trimmedText = change.text.trim();
                // 空内容或纯空格换行，跳过
                if (trimmedText === '') {
                    continue;
                }
                // 单个字符的输入（除非是有意义的字符）
                if (trimmedText.length < ActivityDetector.MIN_VALID_CHARS) {
                    // 允许的单字符：括号、分号、冒号等结构性字符
                    if (!/[(){}\[\];:,.]/.test(trimmedText)) {
                        continue;
                    }
                }
                // 大段文本粘贴（复制代码学习）- 这是有效学习
                if (change.text.length > ActivityDetector.MAX_PASTE_THRESHOLD) {
                    return true;
                }
                // 检查是否为纯粹的日志语句（没有其他代码）
                const isOnlyLogStatement = ActivityDetector.LOG_PATTERNS.some(pattern => pattern.test(change.text));
                // 如果包含日志关键字，但内容较长（可能是调试代码），仍算有效
                if (isOnlyLogStatement && change.text.length < 50) {
                    continue;
                }
                // 通过所有过滤条件，认为是有效活动
                return true;
            }
        }
        return false;
    }
    /**
     * 判断是否为需要忽略的文件
     */
    isIgnoredFile(document) {
        const fileName = document.fileName.toLowerCase();
        // 忽略的文件扩展名
        const ignoredExtensions = [
            '.log',
            '.txt',
            '.md',
            '.json',
            '.xml',
            '.svg',
            '.lock',
            '.gitignore'
        ];
        // 忽略的文件名模式
        const ignoredPatterns = [
            'package-lock.json',
            'yarn.lock',
            'pnpm-lock.yaml',
            '.git',
            'node_modules',
            '.vscode',
            '.idea'
        ];
        // 检查扩展名
        if (ignoredExtensions.some(ext => fileName.endsWith(ext))) {
            return true;
        }
        // 检查文件名模式
        if (ignoredPatterns.some(pattern => fileName.includes(pattern))) {
            return true;
        }
        return false;
    }
}
exports.ActivityDetector = ActivityDetector;
// 日志相关的正则表达式（过滤这些变化）
ActivityDetector.LOG_PATTERNS = [
    /console\.log/,
    /console\.error/,
    /console\.warn/,
    /console\.info/,
    /console\.debug/,
    /print\(/,
    /println\(/,
    /fmt\.Print/,
    /System\.out\.print/,
    /logger\./i,
    /log\./i
];
// 最小有效字符数（单次编辑）
ActivityDetector.MIN_VALID_CHARS = 2;
// 最大单次编辑字符数（超过此数量可能是复制粘贴大段代码，应该算作有效学习）
ActivityDetector.MAX_PASTE_THRESHOLD = 50;
//# sourceMappingURL=ActivityDetector.js.map
```

------

**StudyTracker.js**

```js
"use strict";
Object.defineProperty(exports, "__esModule", { value: true });
exports.StudyTracker = void 0;
const vscode = require("vscode");
const EventEmitter_1 = require("../../infrastructure/events/EventEmitter");
const types_1 = require("../../shared/types");
const constants_1 = require("../../shared/constants");
/**
 * 学习追踪器
 * 负责监听用户活动、记录学习时间、定时上报
 */
class StudyTracker extends EventEmitter_1.EventEmitter {
    constructor(apiClient, authManager, activityDetector, goalManager, logger, offlineManager) {
        super();
        this.apiClient = apiClient;
        this.authManager = authManager;
        this.activityDetector = activityDetector;
        this.goalManager = goalManager;
        this.logger = logger;
        this.offlineManager = offlineManager;
        this.isTracking = false;
        this.lastActivityTime = null;
        this.reportTimer = null;
        this.textChangeDisposable = null;
        this.dayCheckTimer = null;
        this.autoActivityTimer = null;
        this.todayMinutes = 0;
        this.totalMinutes = 0;
        this.lastMilestone = 0;
        this.goalAchievedToday = false;
        this.lastCheckDate = '';
        // 离线期间本地累计的分钟数（用于 UI 展示，网络恢复后以服务器数据为准）
        this.localPendingMinutes = 0;
        this.goalUpdateListener = null;
        this.offlineEventListeners = new Map();
        this.setupGoalListener();
        this.setupOfflineListeners();
    }
    /**
     * 监听离线事件，保持本地统计与 UI 同步
     */
    setupOfflineListeners() {
        const onOfflineActivity = (stats) => {
            this.localPendingMinutes = stats.pendingMinutes;
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        };
        this.offlineManager.on(types_1.AppEvents.OFFLINE_ACTIVITY_RECORDED, onOfflineActivity);
        this.offlineEventListeners.set(types_1.AppEvents.OFFLINE_ACTIVITY_RECORDED, onOfflineActivity);
        const onNetworkOffline = () => {
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        };
        this.offlineManager.on(types_1.AppEvents.NETWORK_OFFLINE, onNetworkOffline);
        this.offlineEventListeners.set(types_1.AppEvents.NETWORK_OFFLINE, onNetworkOffline);
        const onNetworkOnline = async () => {
            // 网络恢复后刷新服务器数据，使本地展示回到权威值
            await this.updateStatistics();
            this.localPendingMinutes = 0;
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        };
        this.offlineManager.on(types_1.AppEvents.NETWORK_ONLINE, onNetworkOnline);
        this.offlineEventListeners.set(types_1.AppEvents.NETWORK_ONLINE, onNetworkOnline);
        const onSynced = async () => {
            await this.updateStatistics();
            this.localPendingMinutes = 0;
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        };
        this.offlineManager.on(types_1.AppEvents.OFFLINE_SYNCED, onSynced);
        this.offlineEventListeners.set(types_1.AppEvents.OFFLINE_SYNCED, onSynced);
        const onHardcoreBadge = () => {
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        };
        this.offlineManager.on(types_1.AppEvents.HARDCORE_BADGE_EARNED, onHardcoreBadge);
        this.offlineEventListeners.set(types_1.AppEvents.HARDCORE_BADGE_EARNED, onHardcoreBadge);
    }
    /**
     * 设置目标变更监听
     */
    setupGoalListener() {
        // 创建监听器函数并保存引用
        this.goalUpdateListener = () => {
            // 当目标更新时，重新检查是否已达成新目标
            const goal = this.goalManager.getGoal();
            if (goal.dailyMinutes > 0 && this.todayMinutes >= goal.dailyMinutes) {
                // 如果当前学习时长已经达到新目标，标记为已达成（但不显示通知）
                this.goalAchievedToday = true;
            }
            else {
                // 如果未达到新目标，重置达成状态（给用户一个新的目标挑战）
                this.goalAchievedToday = false;
            }
        };
        // 监听目标更新事件
        this.goalManager.on(types_1.AppEvents.GOAL_UPDATED, this.goalUpdateListener);
    }
    /**
     * 开始追踪
     */
    async start() {
        if (this.isTracking) {
            this.logger.warn('学习时间记录已在运行');
            return;
        }
        this.logger.info('开始学习时间记录');
        // 获取当前学习统计
        await this.updateStatistics();
        // 初始化当前日期
        this.lastCheckDate = this.getCurrentDate();
        // 初始化里程碑（防止重复提示）
        this.lastMilestone = Math.floor(this.todayMinutes / 60);
        // 初始化目标达成状态（如果启动时已经达成，不再通知）
        const goal = this.goalManager.getGoal();
        this.goalAchievedToday = goal.dailyMinutes > 0 && this.todayMinutes >= goal.dailyMinutes;
        // 监听文档变化
        this.textChangeDisposable = vscode.workspace.onDidChangeTextDocument(this.handleTextChange.bind(this));
        // 启动跨天检查定时器
        this.startDayCheckTimer();
        // <--- 新增下面这 5 行：立即触发首次记录，并每 30 秒自动保活一次
        this.recordActivity();
        this.autoActivityTimer = setInterval(() => {
            this.recordActivity();
        }, 30 * 1000);
        this.isTracking = true;
        this.emit(types_1.AppEvents.TRACKING_STARTED);
        // 发射学习统计更新事件，通知 UI 层更新显示
        this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        this.logger.info(`今日已学习 ${this.todayMinutes} 分钟，累计 ${this.totalMinutes} 分钟`);
    }
    /**
     * 停止追踪
     */
    stop() {
        if (!this.isTracking) {
            return;
        }
        this.logger.info('停止学习追踪');
        this.textChangeDisposable?.dispose();
        this.textChangeDisposable = null;
        this.clearReportTimer();
        this.clearDayCheckTimer();
        // <--- 新增下面这 4 行：停止追踪时清理定时器
        if (this.autoActivityTimer) {
            clearInterval(this.autoActivityTimer);
            this.autoActivityTimer = null;
        }
        this.isTracking = false;
        this.lastActivityTime = null;
        this.lastMilestone = 0;
        this.goalAchievedToday = false;
        this.lastCheckDate = '';
        this.emit(types_1.AppEvents.TRACKING_STOPPED);
    }
    /**
     * 获取统计信息
     * todayMinutes 在离线时会叠加本地待同步分钟数，使 UI 展示不中断
     */
    getStatistics() {
        return {
            todayMinutes: this.todayMinutes + this.localPendingMinutes,
            totalMinutes: this.totalMinutes,
            offlineStats: this.offlineManager.getStats(),
        };
    }
    /**
     * 是否正在追踪
     */
    isTrackingState() {
        return this.isTracking;
    }
    /**
     * 处理文本变化
     */
    handleTextChange(event) {
        // 检查是否为有效的代码变化
        if (!this.activityDetector.isValidActivity(event)) {
            return;
        }
        this.recordActivity();
    }
    /**
     * 记录活动
     */
    recordActivity() {
        const now = Date.now();
        // 如果没有定时器，说明是新的活动周期
        if (!this.reportTimer) {
            this.lastActivityTime = now;
            // 定时上报
            this.reportTimer = setTimeout(() => {
                this.report();
            }, constants_1.TIME.REPORT_INTERVAL);
            this.logger.debug('开始新的学习周期');
        }
        // 更新最后活动时间
        this.lastActivityTime = now;
    }
    /**
     * 上报学习时间
     * - 在线：正常上报并刷新服务器统计
     * - 离线/网络错误：将本次活动写入 OfflineQueue，等待网络恢复后批量补报
     */
    async report() {
        this.logger.info('上报学习时间...');
        const currentDate = this.getCurrentDate();
        const isDayChangedBeforeReport = this.lastCheckDate && currentDate !== this.lastCheckDate;
        if (isDayChangedBeforeReport) {
            this.logger.info(`上报前检测到跨天: ${this.lastCheckDate} -> ${currentDate}`);
            await this.handleDayChanged(currentDate);
        }
        // 若已知离线，直接入队，跳过无效的网络请求
        if (this.offlineManager.isOffline) {
            this.logger.info('当前处于离线模式，将本次活动写入离线队列');
            await this.offlineManager.recordOfflineActivity();
            this.clearReportTimer();
            return;
        }
        const response = await this.apiClient.reportStudyTime();
        // 通知 NetworkMonitor 本次请求结果
        const isNetworkError = !response.statusCode;
        this.offlineManager.notifyRequestResult(response.success, isNetworkError);
        if (response.success) {
            const oldTodayMinutes = this.todayMinutes;
            await this.updateStatistics();
            this.lastCheckDate = currentDate;
            this.logger.info(`学习时间已上报: 今日 ${this.todayMinutes} 分钟，累计 ${this.totalMinutes} 分钟`);
            this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
            this.emit(types_1.AppEvents.STUDY_REPORTED);
            this.checkStudyMilestone(oldTodayMinutes, this.todayMinutes);
            this.checkGoalAchievement(oldTodayMinutes, this.todayMinutes);
            await this.authManager.checkLevelUp();
        }
        else {
            this.logger.error('上报学习时间失败', response.error);
            if (isNetworkError) {
                // 网络错误：将本次活动入队，切换至离线模式
                this.logger.warn('网络异常，本次活动已写入离线队列，网络恢复后将自动补报');
                await this.offlineManager.recordOfflineActivity();
            }
            else if (response.statusCode === 401) {
                this.logger.error('登录状态已失效，请重新登录');
                this.stop();
            }
        }
        this.clearReportTimer();
    }
    /**
     * 更新统计信息
     */
    async updateStatistics() {
        const response = await this.apiClient.getStudyStatistics();
        if (response.success && response.data) {
            this.todayMinutes = response.data.todayMinutes;
            this.totalMinutes = response.data.totalMinutes;
        }
    }
    /**
     * 清理上报定时器
     */
    clearReportTimer() {
        if (this.reportTimer) {
            clearTimeout(this.reportTimer);
            this.reportTimer = null;
        }
        // 重置最后活动时间，避免时间计算错误
        this.lastActivityTime = null;
    }
    /**
     * 获取当前日期（YYYY-MM-DD格式）
     */
    getCurrentDate() {
        const now = new Date();
        const year = now.getFullYear();
        const month = String(now.getMonth() + 1).padStart(2, '0');
        const day = String(now.getDate()).padStart(2, '0');
        return `${year}-${month}-${day}`;
    }
    /**
     * 启动跨天检查定时器
     */
    startDayCheckTimer() {
        // 清理旧的定时器
        this.clearDayCheckTimer();
        // 每30分钟检查一次是否跨天
        this.dayCheckTimer = setInterval(() => {
            this.checkAndHandleDayChange();
        }, constants_1.TIME.DAY_CHECK_INTERVAL);
        this.logger.debug('已启动跨天检查定时器');
    }
    /**
     * 清理跨天检查定时器
     */
    clearDayCheckTimer() {
        if (this.dayCheckTimer) {
            clearInterval(this.dayCheckTimer);
            this.dayCheckTimer = null;
            this.logger.debug('已清理跨天检查定时器');
        }
    }
    /**
     * 检查并处理跨天
     */
    async checkAndHandleDayChange() {
        const currentDate = this.getCurrentDate();
        // 如果日期发生变化，说明跨天了
        if (this.lastCheckDate && currentDate !== this.lastCheckDate) {
            this.logger.info(`检测到跨天: ${this.lastCheckDate} -> ${currentDate}`);
            await this.handleDayChanged(currentDate);
        }
        this.lastCheckDate = currentDate;
    }
    /**
     * 处理跨天后的逻辑
     */
    async handleDayChanged(newDate) {
        this.logger.info('处理跨天逻辑...');
        // 1. 从服务器获取最新的统计数据（服务器应该已经重置了今日时长）
        await this.updateStatistics();
        // 2. 重置里程碑标志（新的一天重新开始计算）
        this.lastMilestone = Math.floor(this.todayMinutes / 60);
        // 3. 重置目标达成标志（新的一天可以再次提醒）
        this.goalAchievedToday = false;
        // 4. 发射更新事件，通知 UI 刷新
        this.emit(types_1.AppEvents.STUDY_UPDATED, this.getStatistics());
        this.logger.info(`跨天处理完成: 新日期 ${newDate}, 今日学习 ${this.todayMinutes} 分钟`);
        // 5. 可选：显示一个新的一天的提示
        if (this.todayMinutes === 0) {
            vscode.window.showInformationMessage('🌅 新的一天开始了！继续加油学习吧！');
        }
    }
    /**
     * 检查学习里程碑（整点小时）
     */
    checkStudyMilestone(oldMinutes, newMinutes) {
        // 计算达到的整点小时数
        const oldHours = Math.floor(oldMinutes / 60);
        const newHours = Math.floor(newMinutes / 60);
        // 如果跨过了一个整点小时，且不是之前提示过的
        if (newHours > oldHours && newHours > this.lastMilestone) {
            this.lastMilestone = newHours;
            this.showMilestoneCongratulation(newHours, newMinutes);
        }
    }
    /**
     * 显示里程碑祝贺
     */
    showMilestoneCongratulation(hours, totalMinutes) {
        const messages = [
            `🎉 太棒了！今天已经学习了 ${hours} 小时！`,
            `💪 坚持就是胜利！已完成 ${hours} 小时学习！`,
            `🌟 真努力！今日学习时长达到 ${hours} 小时！`,
            `🔥 持续学习中！已经学了 ${hours} 个小时了！`,
            `👏 了不起！今天学习 ${hours} 小时，继续加油！`
        ];
        // 根据小时数选择不同的鼓励语
        let encouragement = '';
        if (hours === 1) {
            encouragement = '良好的开始，继续保持！';
        }
        else if (hours === 2) {
            encouragement = '学习状态很棒，再接再厉！';
        }
        else if (hours === 3) {
            encouragement = '专注力满分！注意适当休息哦～';
        }
        else if (hours === 4) {
            encouragement = '学习马拉松！记得劳逸结合～';
        }
        else if (hours >= 5) {
            encouragement = '学习之星！一定要注意休息！';
        }
        // 随机选择一条消息
        const message = messages[Math.floor(Math.random() * messages.length)];
        const fullMessage = `${message}\n\n${encouragement}`;
        // 显示通知
        vscode.window.showInformationMessage(fullMessage);
        // 记录日志
        this.logger.info(`🎉 学习里程碑: ${hours}小时 (${totalMinutes}分钟)`);
    }
    /**
     * 检查每日目标达成
     */
    checkGoalAchievement(oldMinutes, newMinutes) {
        const goal = this.goalManager.getGoal();
        // 如果没有设置目标，或者已经通知过今天的目标达成，则跳过
        if (goal.dailyMinutes === 0 || this.goalAchievedToday) {
            return;
        }
        // 检查是否刚好达成目标（从未达成到达成）
        const wasNotAchieved = oldMinutes < goal.dailyMinutes;
        const isNowAchieved = newMinutes >= goal.dailyMinutes;
        if (wasNotAchieved && isNowAchieved) {
            this.goalAchievedToday = true;
            this.showGoalAchievementCongratulation(goal.dailyMinutes, newMinutes);
        }
    }
    /**
     * 显示目标达成祝贺
     */
    showGoalAchievementCongratulation(goalMinutes, actualMinutes) {
        const progress = this.goalManager.getDailyProgress(actualMinutes);
        const messages = [
            `🎯 太棒了！今日学习目标已达成！`,
            `🏆 成功完成今日学习目标！`,
            `✨ 恭喜！今天的学习目标达成了！`,
            `🌟 干得漂亮！今日目标已完成！`,
            `💯 给力！今日学习目标已达成！`
        ];
        const encouragements = [
            '坚持就是胜利，明天继续加油！',
            '学习的路上，你从不孤单！',
            '每一天的努力，都会成为进步的阶梯！',
            '今日事今日毕，你做到了！',
            '持之以恒，必有所成！'
        ];
        // 随机选择消息
        const message = messages[Math.floor(Math.random() * messages.length)];
        const encouragement = encouragements[Math.floor(Math.random() * encouragements.length)];
        const fullMessage = `${message}\n\n目标：${goalMinutes} 分钟\n实际：${actualMinutes} 分钟 (${progress}%)\n\n${encouragement}`;
        // 显示通知
        vscode.window.showInformationMessage(fullMessage, '太好了！');
        // 记录日志
        this.logger.info(`🎯 每日目标达成: 目标${goalMinutes}分钟，实际${actualMinutes}分钟`);
    }
    /**
     * 清理资源
     */
    dispose() {
        this.stop();
        if (this.goalUpdateListener) {
            this.goalManager.off(types_1.AppEvents.GOAL_UPDATED, this.goalUpdateListener);
            this.goalUpdateListener = null;
        }
        // 精确移除所有离线事件监听器
        this.offlineEventListeners.forEach((listener, event) => {
            this.offlineManager.off(event, listener);
        });
        this.offlineEventListeners.clear();
        this.removeAllListeners();
    }
}
exports.StudyTracker = StudyTracker;
//# sourceMappingURL=StudyTracker.js.map
```

------

# 总结：

修改两个有关心跳包的js就可以后台挂机vscode来刷时长了，后面该干嘛干嘛了，插件会以三分钟一个周期来增加时长的了，有图有真相。

![](lanqiao.png)