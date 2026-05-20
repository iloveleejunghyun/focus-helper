<template>
  <view class="container">
    <view class="hero">
      <text class="hero-emoji">🧠</text>
      <text class="hero-title">专注力训练</text>
      <text class="hero-subtitle">每天练习，注意力越来越棒！</text>
    </view>

    <view class="card">
      <text class="card-title">家长设置</text>

      <text class="label">选择题目数量</text>
      <view class="preset-grid">
        <view
          v-for="n in presets"
          :key="n"
          class="preset-btn"
          :class="{ active: questionCount === n }"
          @tap="questionCount = n"
        >
          <text class="preset-num">{{ n }}</text>
          <text class="preset-sub">题</text>
        </view>
      </view>

      <view class="custom-row">
        <text class="label">自定义数量：</text>
        <input
          class="custom-input"
          type="number"
          :value="String(questionCount)"
          placeholder="输入题数"
          @input="onCustomInput"
        />
      </view>

      <view class="time-hint">
        <text class="hint-icon">⏱</text>
        <text class="hint-text">预计用时：约 {{ estimatedMinutes }} 分钟</text>
      </view>
    </view>

    <view class="card">
      <text class="card-title">题型说明</text>
      <view class="rule-row">
        <text class="rule-icon">➕</text>
        <text class="rule-text">个位数加法（1~9 + 1~9）</text>
      </view>
      <view class="rule-row">
        <text class="rule-icon">➖</text>
        <text class="rule-text">个位数减法（结果 ≥ 0）</text>
      </view>
      <view class="rule-row">
        <text class="rule-icon">🎯</text>
        <text class="rule-text">每题 3 个选项，选出正确答案</text>
      </view>
    </view>

    <button class="start-btn" @tap="startPractice">
      开始答题 🚀
    </button>
  </view>
</template>

<script>
export default {
  data() {
    return {
      questionCount: 20,
      presets: [10, 20, 50, 100, 200, 300]
    }
  },
  computed: {
    estimatedMinutes() {
      const seconds = this.questionCount * 6
      const minutes = Math.round(seconds / 60)
      return minutes < 1 ? '< 1' : minutes
    }
  },
  methods: {
    onCustomInput(e) {
      const val = parseInt(e.detail.value)
      if (!isNaN(val) && val > 0) {
        this.questionCount = val
      }
    },
    startPractice() {
      if (this.questionCount < 1) {
        uni.showToast({ title: '请设置题目数量', icon: 'none' })
        return
      }
      uni.navigateTo({
        url: `/pages/practice/practice?count=${this.questionCount}`
      })
    }
  }
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: linear-gradient(160deg, #EEF0FF 0%, #F5F5F5 50%);
  padding: 40rpx 32rpx 60rpx;
}

.hero {
  display: flex;
  flex-direction: column;
  align-items: center;
  padding: 40rpx 0 48rpx;

  .hero-emoji {
    font-size: 96rpx;
    line-height: 1.2;
  }
  .hero-title {
    font-size: 56rpx;
    font-weight: 800;
    color: #2D2D6E;
    margin-top: 16rpx;
  }
  .hero-subtitle {
    font-size: 28rpx;
    color: #8888AA;
    margin-top: 12rpx;
  }
}

.card {
  background: #FFFFFF;
  border-radius: 24rpx;
  padding: 40rpx;
  margin-bottom: 28rpx;
  box-shadow: 0 4rpx 24rpx rgba(108, 99, 255, 0.08);

  .card-title {
    font-size: 32rpx;
    font-weight: 700;
    color: #2D2D6E;
    margin-bottom: 32rpx;
    display: block;
  }
}

.label {
  font-size: 28rpx;
  color: #555577;
  margin-bottom: 20rpx;
  display: block;
}

.preset-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20rpx;
  margin-bottom: 32rpx;
}

.preset-btn {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border: 3rpx solid #E0DEFF;
  border-radius: 16rpx;
  padding: 24rpx 12rpx;
  background: #FAFAFF;
  transition: all 0.2s;

  &.active {
    border-color: #6C63FF;
    background: #6C63FF;

    .preset-num,
    .preset-sub {
      color: #FFFFFF;
    }
  }

  .preset-num {
    font-size: 44rpx;
    font-weight: 800;
    color: #6C63FF;
    line-height: 1.1;
  }
  .preset-sub {
    font-size: 22rpx;
    color: #9999BB;
    margin-top: 4rpx;
  }
}

.custom-row {
  display: flex;
  align-items: center;
  gap: 16rpx;

  .label {
    margin: 0;
    white-space: nowrap;
    flex-shrink: 0;
  }

  .custom-input {
    flex: 1;
    border: 2rpx solid #E0DEFF;
    border-radius: 12rpx;
    padding: 16rpx 24rpx;
    font-size: 28rpx;
    color: #2D2D6E;
    background: #FAFAFF;
  }
}

.time-hint {
  display: flex;
  align-items: center;
  gap: 12rpx;
  margin-top: 28rpx;
  background: #FFF8E1;
  border-radius: 12rpx;
  padding: 16rpx 24rpx;

  .hint-icon {
    font-size: 32rpx;
  }
  .hint-text {
    font-size: 26rpx;
    color: #AA8800;
  }
}

.rule-row {
  display: flex;
  align-items: center;
  gap: 20rpx;
  margin-bottom: 24rpx;

  &:last-child {
    margin-bottom: 0;
  }

  .rule-icon {
    font-size: 36rpx;
    width: 48rpx;
    text-align: center;
  }
  .rule-text {
    font-size: 28rpx;
    color: #444466;
  }
}

.start-btn {
  width: 100%;
  height: 100rpx;
  background: linear-gradient(135deg, #6C63FF, #9B94FF);
  color: #FFFFFF;
  font-size: 36rpx;
  font-weight: 700;
  border-radius: 50rpx;
  border: none;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 8rpx 32rpx rgba(108, 99, 255, 0.4);
  margin-top: 8rpx;
}
</style>
