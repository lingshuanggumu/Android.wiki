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
ArrayList<ActivityStack> mStacks
### ArrayList<ActivityRecord>
1. mLRUActivities
2. mNoAnimActivities
3. mUndrawnActivitiesBelowTopTranslucent
### ArrayList<TaskRecord>
mTaskHistory
### ArrayList<TaskGroup>
mValidateAppTokens
