# ActivityStack
## 重要成员变量
### ActivityRecord
1. mPausingActivity
2. mLastPausedActivity
3. mLastNoHistoryActivity
4. mResumedActivity
5. mLastStartedActivity
6. mTranslucentActivityWaiting
### ActivityStack
ArrayList\<ActivityStack\> mStacks
### ArrayList\<ActivityRecord\>
1. mLRUActivities
2. mNoAnimActivities
3. mUndrawnActivitiesBelowTopTranslucent
### ArrayList\<TaskRecord\>
mTaskHistory
### ArrayList\<TaskGroup\>
mValidateAppTokens
# ActivityStackSupervisor
## 重要成员变量
### ActivityStack
1. mHomeStack
2. mFocusedStack
3. mLastFocusedStack
### ArrayList\<ActivityRecord\>
1. mWaitingVisibleActivities
2. mStoppingActivities
3. mFinishingActivities
4. mGoingToSleepActivities
5. mMultiWindowModeChangedActivities
6. mPipModeChangedActivities
### ArrayList\<TaskRecord\>
mLockTaskModeTasks