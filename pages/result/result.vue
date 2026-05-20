<template>
  <view class="container">
    <!-- 大评分区 -->
    <view class="score-hero">
      <text class="trophy">{{ trophy }}</text>
      <text class="percent-text">{{ percent }}%</text>
      <text class="percent-label">答对率</text>
      <view class="stat-row">
        <view class="stat-item">
          <text class="stat-num correct-color">{{ correct }}</text>
          <text class="stat-desc">答对</text>
        </view>
        <view class="stat-divider" />
        <view class="stat-item">
          <text class="stat-num wrong-color">{{ wrong }}</text>
          <text class="stat-desc">答错</text>
        </view>
        <view class="stat-divider" />
        <view class="stat-item">
          <text class="stat-num time-color">{{ formattedTime }}</text>
          <text class="stat-desc">用时</text>
        </view>
      </view>
      <view class="encourage-box">
        <text class="encourage-text">{{ encourageMsg }}</text>
      </view>
    </view>

    <!-- 错题列表 -->
    <view v-if="wrongList.length > 0" class="card">
      <text class="card-title">❌ 错题回顾（共 {{ wrongList.length }} 题）</text>
      <view
        v-for="(item, idx) in wrongList"
        :key="idx"
        class="wrong-item"
      >
        <view class="wrong-left">
          <text class="wrong-idx">{{ idx + 1 }}</text>
          <text class="wrong-question">{{ item.question }} = ?</text>
        </view>
        <view class="wrong-right">
          <view class="answer-tag your-answer">
            <text>你答：{{ item.selected }}</text>
          </view>
          <view class="answer-tag correct-answer">
            <text>正确：{{ item.correct }}</text>
          </view>
        </view>
      </view>
    </view>

    <view v-else class="card perfect">
      <text class="perfect-emoji">🏆</text>
      <text class="perfect-text">全对！完美成绩！</text>
    </view>

    <!-- 操作按钮 -->
    <view class="action-row">
      <button class="btn-retry" @tap="retry">再来一次 🔄</button>
      <button class="btn-home" @tap="goHome">返回首页 🏠</button>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      correct: 0,
      total: 0,
      elapsed: 0,
      wrongList: []
    }
  },
  computed: {
    wrong() {
      return this.total - this.correct
    },
    percent() {
      if (this.total === 0) return 0
      return Math.round((this.correct / this.total) * 100)
    },
    trophy() {
      if (this.percent === 100) return '🏆'
      if (this.percent >= 90) return '🥇'
      if (this.percent >= 70) return '🥈'
      if (this.percent >= 50) return '🥉'
      return '💪'
    },
    formattedTime() {
      const m = Math.floor(this.elapsed / 60)
      const s = this.elapsed % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    },
    encourageMsg() {
      if (this.percent === 100) return '满分！你真的太厉害了！'
      if (this.percent >= 90) return '非常棒！继续保持这个状态！'
      if (this.percent >= 70) return '做得不错！下次一定能更好！'
      if (this.percent >= 50) return '加油！多练习就会越来越好！'
      return '没关系，失败是成功之母，继续练习！'
    }
  },
  onLoad(options) {
    this.correct = parseInt(options.correct) || 0
    this.total = parseInt(options.total) || 0
    this.elapsed = parseInt(options.elapsed) || 0
    try {
      this.wrongList = JSON.parse(decodeURIComponent(options.wrongList || '[]'))
    } catch {
      this.wrongList = []
    }
  },
  methods: {
    retry() {
      uni.redirectTo({
        url: `/pages/practice/practice?count=${this.total}`
      })
    },
    goHome() {
      uni.reLaunch({ url: '/pages/index/index' })
    }
  }
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: linear-gradient(160deg, #EEF0FF 0%, #F5F5F5 60%);
  padding: 32rpx 32rpx 60rpx;
}

/* ---- Score Hero ---- */
.score-hero {
  background: linear-gradient(135deg, #6C63FF, #9B94FF);
  border-radius: 32rpx;
  padding: 56rpx 40rpx 48rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 32rpx;
  box-shadow: 0 12rpx 48rpx rgba(108, 99, 255, 0.35);

  .trophy {
    font-size: 96rpx;
    line-height: 1.1;
    margin-bottom: 16rpx;
  }
  .percent-text {
    font-size: 112rpx;
    font-weight: 900;
    color: #FFFFFF;
    line-height: 1;
  }
  .percent-label {
    font-size: 28rpx;
    color: rgba(255, 255, 255, 0.75);
    margin-top: 8rpx;
    margin-bottom: 36rpx;
  }
}

.stat-row {
  display: flex;
  align-items: center;
  gap: 0;
  background: rgba(255, 255, 255, 0.15);
  border-radius: 20rpx;
  padding: 24rpx 48rpx;
  width: 100%;
}

.stat-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 8rpx;

  .stat-num {
    font-size: 48rpx;
    font-weight: 800;
  }
  .stat-desc {
    font-size: 22rpx;
    color: rgba(255, 255, 255, 0.7);
  }

  .correct-color { color: #AAFFCC; }
  .wrong-color   { color: #FFB3C1; }
  .time-color    { color: #FFE599; }
}

.stat-divider {
  width: 2rpx;
  height: 64rpx;
  background: rgba(255, 255, 255, 0.25);
}

.encourage-box {
  margin-top: 28rpx;
  background: rgba(255, 255, 255, 0.2);
  border-radius: 12rpx;
  padding: 16rpx 32rpx;

  .encourage-text {
    font-size: 26rpx;
    color: #FFFFFF;
    font-weight: 600;
  }
}

/* ---- Card ---- */
.card {
  background: #FFFFFF;
  border-radius: 24rpx;
  padding: 40rpx;
  margin-bottom: 28rpx;
  box-shadow: 0 4rpx 24rpx rgba(108, 99, 255, 0.08);

  .card-title {
    font-size: 30rpx;
    font-weight: 700;
    color: #2D2D6E;
    margin-bottom: 32rpx;
    display: block;
  }
}

.wrong-item {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 24rpx 0;
  border-bottom: 1rpx solid #F0F0F8;

  &:last-child {
    border-bottom: none;
    padding-bottom: 0;
  }
}

.wrong-left {
  display: flex;
  align-items: center;
  gap: 16rpx;

  .wrong-idx {
    width: 44rpx;
    height: 44rpx;
    background: #F0EEFF;
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 22rpx;
    color: #6C63FF;
    font-weight: 700;
    text-align: center;
    line-height: 44rpx;
  }
  .wrong-question {
    font-size: 32rpx;
    font-weight: 700;
    color: #2D2D6E;
  }
}

.wrong-right {
  display: flex;
  flex-direction: column;
  align-items: flex-end;
  gap: 8rpx;
}

.answer-tag {
  border-radius: 8rpx;
  padding: 6rpx 16rpx;
  font-size: 22rpx;
  font-weight: 600;

  &.your-answer {
    background: #FFF0F3;
    color: #FF4466;
  }
  &.correct-answer {
    background: #E6FFF5;
    color: #00AA55;
  }
}

/* ---- Perfect ---- */
.card.perfect {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 60rpx 40rpx;

  .perfect-emoji {
    font-size: 80rpx;
    margin-bottom: 20rpx;
  }
  .perfect-text {
    font-size: 36rpx;
    font-weight: 700;
    color: #2D2D6E;
  }
}

/* ---- Action Buttons ---- */
.action-row {
  display: flex;
  gap: 24rpx;
}

.btn-retry {
  flex: 1;
  height: 96rpx;
  background: linear-gradient(135deg, #6C63FF, #9B94FF);
  color: #FFFFFF;
  font-size: 30rpx;
  font-weight: 700;
  border-radius: 48rpx;
  border: none;
  box-shadow: 0 6rpx 24rpx rgba(108, 99, 255, 0.35);
  display: flex;
  align-items: center;
  justify-content: center;
}

.btn-home {
  flex: 1;
  height: 96rpx;
  background: #FFFFFF;
  color: #6C63FF;
  font-size: 30rpx;
  font-weight: 700;
  border-radius: 48rpx;
  border: 3rpx solid #6C63FF;
  box-shadow: 0 4rpx 16rpx rgba(108, 99, 255, 0.1);
  display: flex;
  align-items: center;
  justify-content: center;
}
</style>
