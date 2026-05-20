<template>
  <view class="container">
    <!-- 顶部进度区 -->
    <view class="header">
      <view class="progress-info">
        <text class="progress-text">第 {{ current + 1 }} 题 / 共 {{ total }} 题</text>
        <text class="timer-text">⏱ {{ formattedTime }}</text>
      </view>
      <view class="progress-bar-bg">
        <view class="progress-bar-fill" :style="{ width: progressPercent + '%' }" />
      </view>
      <view class="score-row">
        <text class="score-correct">✅ 答对 {{ correctCount }}</text>
        <text class="score-wrong">❌ 答错 {{ wrongCount }}</text>
      </view>
    </view>

    <!-- 题目卡片 -->
    <view class="question-card" :class="{ shake: shaking }">
      <text class="question-label">计算下面的式子</text>
      <text class="question-text">{{ questionText }}</text>
    </view>

    <!-- 答案选项 -->
    <view class="options">
      <view
        v-for="(opt, idx) in options"
        :key="idx"
        class="option-btn"
        :class="getOptionClass(idx)"
        @tap="onAnswer(idx)"
      >
        <text class="option-text">{{ opt }}</text>
      </view>
    </view>

    <!-- 答题反馈 -->
    <view v-if="feedback" class="feedback" :class="feedback.type">
      <text class="feedback-emoji">{{ feedback.emoji }}</text>
      <text class="feedback-msg">{{ feedback.msg }}</text>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      total: 10,
      current: 0,
      questions: [],
      options: [],
      correctIndex: 0,
      selectedIndex: null,
      answered: false,
      correctCount: 0,
      wrongCount: 0,
      wrongList: [],
      feedback: null,
      shaking: false,
      startTime: null,
      elapsed: 0,
      timerInterval: null
    }
  },
  computed: {
    progressPercent() {
      return Math.round((this.current / this.total) * 100)
    },
    questionText() {
      const q = this.questions[this.current]
      if (!q) return ''
      return `${q.a} ${q.op} ${q.b} = ?`
    },
    formattedTime() {
      const m = Math.floor(this.elapsed / 60)
      const s = this.elapsed % 60
      return `${String(m).padStart(2, '0')}:${String(s).padStart(2, '0')}`
    }
  },
  onLoad(options) {
    this.total = parseInt(options.count) || 10
    this.generateAllQuestions()
    this.loadQuestion()
    this.startTime = Date.now()
    this.timerInterval = setInterval(() => {
      this.elapsed = Math.floor((Date.now() - this.startTime) / 1000)
    }, 1000)
  },
  onUnload() {
    clearInterval(this.timerInterval)
  },
  methods: {
    generateAllQuestions() {
      this.questions = Array.from({ length: this.total }, () => this.generateOne())
    },
    generateOne() {
      const useAdd = Math.random() < 0.5
      let a = this.randInt(1, 9)
      let b = this.randInt(1, 9)
      if (!useAdd) {
        if (a < b) [a, b] = [b, a]
      }
      return {
        a,
        b,
        op: useAdd ? '+' : '−',
        answer: useAdd ? a + b : a - b
      }
    },
    loadQuestion() {
      const q = this.questions[this.current]
      this.correctIndex = this.randInt(0, 2)
      this.options = this.generateOptions(q.answer)
      this.selectedIndex = null
      this.answered = false
      this.feedback = null
    },
    generateOptions(correct) {
      const opts = [correct]
      const used = new Set([correct])
      while (opts.length < 3) {
        const delta = this.randInt(1, 5) * (Math.random() < 0.5 ? 1 : -1)
        const wrong = correct + delta
        if (!used.has(wrong) && wrong >= 0 && wrong <= 18) {
          opts.push(wrong)
          used.add(wrong)
        }
      }
      // shuffle into the correct position
      const shuffled = [null, null, null]
      const correctPos = this.randInt(0, 2)
      shuffled[correctPos] = correct
      let fill = 1
      for (let i = 0; i < 3; i++) {
        if (shuffled[i] === null) {
          shuffled[i] = opts[fill++]
        }
      }
      this.correctIndex = correctPos
      return shuffled
    },
    onAnswer(idx) {
      if (this.answered) return
      this.answered = true
      this.selectedIndex = idx

      if (idx === this.correctIndex) {
        this.correctCount++
        this.feedback = { type: 'correct', emoji: '🎉', msg: '太棒了，答对了！' }
      } else {
        this.wrongCount++
        const q = this.questions[this.current]
        this.wrongList.push({
          question: `${q.a} ${q.op} ${q.b}`,
          correct: q.answer,
          selected: this.options[idx]
        })
        this.feedback = { type: 'wrong', emoji: '😅', msg: `答错了，正确答案是 ${q.answer}` }
        this.shaking = true
        setTimeout(() => { this.shaking = false }, 500)
      }

      setTimeout(() => {
        if (this.current + 1 >= this.total) {
          this.finish()
        } else {
          this.current++
          this.loadQuestion()
        }
      }, 900)
    },
    getOptionClass(idx) {
      if (!this.answered) return ''
      if (idx === this.correctIndex) return 'correct'
      if (idx === this.selectedIndex) return 'wrong'
      return 'dim'
    },
    finish() {
      clearInterval(this.timerInterval)
      uni.redirectTo({
        url: `/pages/result/result?correct=${this.correctCount}&total=${this.total}&elapsed=${this.elapsed}&wrongList=${encodeURIComponent(JSON.stringify(this.wrongList))}`
      })
    },
    randInt(min, max) {
      return Math.floor(Math.random() * (max - min + 1)) + min
    }
  }
}
</script>

<style lang="scss" scoped>
.container {
  min-height: 100vh;
  background: linear-gradient(160deg, #EEF0FF 0%, #F5F5F5 60%);
  padding: 32rpx;
  display: flex;
  flex-direction: column;
}

/* ---- Header ---- */
.header {
  margin-bottom: 40rpx;
}

.progress-info {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16rpx;

  .progress-text {
    font-size: 28rpx;
    color: #555577;
    font-weight: 600;
  }
  .timer-text {
    font-size: 26rpx;
    color: #8888AA;
  }
}

.progress-bar-bg {
  height: 16rpx;
  background: #E0DEFF;
  border-radius: 8rpx;
  overflow: hidden;
  margin-bottom: 16rpx;
}

.progress-bar-fill {
  height: 100%;
  background: linear-gradient(90deg, #6C63FF, #FF6584);
  border-radius: 8rpx;
  transition: width 0.4s ease;
}

.score-row {
  display: flex;
  gap: 24rpx;

  .score-correct {
    font-size: 24rpx;
    color: #00AA66;
  }
  .score-wrong {
    font-size: 24rpx;
    color: #FF4466;
  }
}

/* ---- Question Card ---- */
.question-card {
  background: #FFFFFF;
  border-radius: 32rpx;
  padding: 60rpx 40rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  box-shadow: 0 8rpx 40rpx rgba(108, 99, 255, 0.12);
  margin-bottom: 48rpx;
  transition: transform 0.1s;

  &.shake {
    animation: shake 0.5s;
  }

  .question-label {
    font-size: 26rpx;
    color: #AAAACC;
    margin-bottom: 28rpx;
  }

  .question-text {
    font-size: 96rpx;
    font-weight: 900;
    color: #2D2D6E;
    letter-spacing: 8rpx;
  }
}

@keyframes shake {
  0%   { transform: translateX(0); }
  20%  { transform: translateX(-16rpx); }
  40%  { transform: translateX(16rpx); }
  60%  { transform: translateX(-10rpx); }
  80%  { transform: translateX(10rpx); }
  100% { transform: translateX(0); }
}

/* ---- Options ---- */
.options {
  display: flex;
  flex-direction: column;
  gap: 24rpx;
  margin-bottom: 40rpx;
}

.option-btn {
  background: #FFFFFF;
  border: 4rpx solid #E0DEFF;
  border-radius: 24rpx;
  padding: 36rpx 0;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4rpx 16rpx rgba(108, 99, 255, 0.06);
  transition: all 0.2s;

  &.correct {
    border-color: #00CC77;
    background: #E6FFF5;
    .option-text { color: #00AA55; }
  }
  &.wrong {
    border-color: #FF4466;
    background: #FFF0F3;
    .option-text { color: #FF4466; }
  }
  &.dim {
    opacity: 0.4;
  }

  .option-text {
    font-size: 72rpx;
    font-weight: 800;
    color: #6C63FF;
  }
}

/* ---- Feedback ---- */
.feedback {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 16rpx;
  padding: 24rpx 40rpx;
  border-radius: 16rpx;
  animation: fadeIn 0.3s;

  &.correct {
    background: #E6FFF5;
    .feedback-msg { color: #00AA55; }
  }
  &.wrong {
    background: #FFF0F3;
    .feedback-msg { color: #FF4466; }
  }

  .feedback-emoji {
    font-size: 40rpx;
  }
  .feedback-msg {
    font-size: 28rpx;
    font-weight: 600;
  }
}

@keyframes fadeIn {
  from { opacity: 0; transform: translateY(10rpx); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
