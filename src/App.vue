<template>
  <div class="page-shell">
    <div class="ambient ambient-1"></div>
    <div class="ambient ambient-2"></div>
    <div class="ambient ambient-3"></div>
    <div class="grid-mask"></div>

    <transition name="intro-fade">
      <section v-if="showIntro" class="intro-screen">
        <div class="intro-card">
          <p class="intro-kicker">A letter prepared with sincerity</p>
          <h1 class="intro-title">
            <span>{{ typedText }}</span>
            <i class="typing-cursor"></i>
          </h1>
          <p class="intro-subtitle" :class="{ visible: introDone }">
            不是临时起意，是赵鹏程认真想说给张淮清听的话。
          </p>
          <button
            class="enter-btn"
            :class="{ visible: introDone }"
            @click="showIntro = false"
          >
            进入这封告白
          </button>
        </div>
      </section>
    </transition>

    <main class="hero-card" :class="{ blurred: showIntro }">
      <section class="hero-top">
        <div class="hero-copy">
          <span class="badge">For 张淮清</span>
          <h2>
            张淮清，<br />
            我想把喜欢这件事，认真讲给你听。
          </h2>
          <p class="subtitle">
            我叫 <strong>赵鹏程</strong>。这个页面不是模板，也不是随手拼出来的热闹，
            而是我想郑重地告诉你：从认识你开始，我对未来的想象，慢慢都有了你的样子。
          </p>

          <div class="cta-group">
            <button class="primary-btn" @click="showLetter = true">打开我的心里话</button>
            <a class="ghost-btn" href="#memories">看看我为什么心动</a>
          </div>
        </div>

        <div class="hero-side">
          <article class="stat-card highlight">
            <p class="stat-label">我们已经相识</p>
            <p class="stat-value">{{ daysTogether }}<span>天</span></p>
            <p class="stat-note">从 {{ meetDateText }} 开始计算，每一天都算数。</p>
          </article>

          <article class="stat-card">
            <p class="stat-label">此刻的心情</p>
            <p class="mini-quote">“不是随便喜欢，是认真想靠近。”</p>
          </article>

          <article class="stat-card">
            <p class="stat-label">赵鹏程想要的结果</p>
            <p class="mini-quote">希望张淮清看完以后，会知道自己被偏爱得很认真。</p>
          </article>
        </div>
      </section>

      <section class="section-panel promise-panel">
        <div>
          <p class="section-kicker">不是一句空话</p>
          <h3>我想给你的，不只是喜欢，还有被认真对待的感觉。</h3>
        </div>
        <div class="promise-grid">
          <article class="promise-card" v-for="item in promises" :key="item.title">
            <span class="promise-icon">{{ item.icon }}</span>
            <h4>{{ item.title }}</h4>
            <p>{{ item.text }}</p>
          </article>
        </div>
      </section>

      <section id="memories" class="memory-grid">
        <article class="memory-card" v-for="item in reasons" :key="item.title">
          <p class="memory-tag">{{ item.tag }}</p>
          <h3>{{ item.title }}</h3>
          <p>{{ item.text }}</p>
        </article>
      </section>

      <section class="timeline-card section-panel">
        <div>
          <p class="section-kicker">喜欢的轨迹</p>
          <h3>从注意你，到想站在你身边</h3>
        </div>

        <div class="timeline-list">
          <div class="timeline-item" v-for="event in timeline" :key="event.time">
            <div class="timeline-dot"></div>
            <div>
              <p class="timeline-time">{{ event.time }}</p>
              <p class="timeline-text">{{ event.text }}</p>
            </div>
          </div>
        </div>
      </section>

      <section class="final-card section-panel" id="answer">
        <p class="section-kicker">最后一句，最重要</p>
        <h3>张淮清，你愿意和赵鹏程试试看吗？</h3>
        <p class="final-question">
          我想把“喜欢你”从一句话，变成以后每一天都能被你感受到的偏爱。
        </p>

        <div
          ref="choiceZone"
          class="choice-group playful-zone"
          @mousemove="handleZoneMouseMove"
          @mouseleave="resetThinkButton"
        >
          <button class="choice-btn yes" @click="chooseAnswer('yes')">愿意</button>
          <button
            class="choice-btn think evasive"
            :style="thinkButtonStyle"
            @click="chooseAnswer('think')"
            @mouseenter="evadeThinkButton"
          >
            再想想
          </button>
        </div>

        <transition name="card-pop" mode="out-in">
          <div v-if="answer === 'yes'" key="yes" class="answer-card success">
            <p class="answer-emoji">💞</p>
            <h4>那就从今天开始，光明正大地偏爱你。</h4>
            <p>
              赵鹏程会把这份喜欢落实到细节里：认真、温柔、稳定，和越来越多值得纪念的以后。
            </p>
          </div>
          <div v-else-if="answer === 'think'" key="think" class="answer-card waiting">
            <p class="answer-emoji">🌷</p>
            <h4>没关系，我愿意把耐心留给你。</h4>
            <p>
              你可以慢慢想，我不催你。因为真正想认真走近你的人，不会只会着急表态，也会认真等你答案。
            </p>
          </div>
          <div v-else key="idle" class="answer-card idle">
            <p class="answer-emoji">✨</p>
            <h4>答案不着急，先把这份心意收下。</h4>
            <p>如果你愿意，就点“愿意”；如果你想再看看，我也乖乖等着。</p>
          </div>
        </transition>
      </section>
    </main>

    <transition name="fade">
      <div v-if="showLetter" class="overlay" @click.self="showLetter = false">
        <div class="letter-modal">
          <button class="close-btn" @click="showLetter = false">×</button>
          <p class="letter-label">只写给张淮清</p>
          <h3>我想把喜欢说得更明白一点</h3>
          <p>
            你出现以后，我开始对很多平凡时刻有了期待。看到你的消息会开心，和你说话会放松，想起你的时候，心里会很安静，也会很亮。
          </p>
          <p>
            我知道喜欢不该只是热烈那一下，所以我想给你的，不是一时上头，而是认真、稳定、不会敷衍的靠近。这个网页只是开始，我更想把以后的每一次在意，都做得比这页更具体。
          </p>
          <p class="letter-ending">
            张淮清，如果你愿意，赵鹏程想从今天起，堂堂正正地把偏爱给你。
          </p>
        </div>
      </div>
    </transition>
  </div>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, ref } from 'vue'

const showLetter = ref(false)
const showIntro = ref(true)
const typedText = ref('')
const introDone = ref(false)
const answer = ref('')
const choiceZone = ref(null)
const thinkOffset = ref({ x: 0, y: 0 })
const canEvade = ref(true)

const introLine = '张淮清，赵鹏程有一段很认真的心意，想亲手交给你。'
const meetDate = new Date('2026-03-15T00:00:00+08:00')

let typeTimer = null

const meetDateText = computed(() => {
  const year = meetDate.getFullYear()
  const month = String(meetDate.getMonth() + 1).padStart(2, '0')
  const day = String(meetDate.getDate()).padStart(2, '0')
  return `${year}.${month}.${day}`
})

const daysTogether = computed(() => {
  const now = new Date()
  const diff = now.getTime() - meetDate.getTime()
  return Math.max(1, Math.floor(diff / (1000 * 60 * 60 * 24)) + 1)
})

const reasons = [
  {
    tag: '心动理由 01',
    title: '你让我觉得，靠近是一件很自然的事',
    text: '不是刻意找话题，不是硬撑气氛，而是和你说话的时候，我总会不自觉放松下来。'
  },
  {
    tag: '心动理由 02',
    title: '你有一种让人想认真对待的特别',
    text: '所以我不想用一句轻飘飘的“我喜欢你”带过，而是想把郑重、审美和诚意都摆在你面前。'
  },
  {
    tag: '心动理由 03',
    title: '想到以后时，我开始会下意识带上你',
    text: '这大概就是喜欢慢慢变深的样子：不是一瞬间的热闹，而是越来越想和你拥有以后。'
  }
]

const promises = [
  {
    icon: '✦',
    title: '认真回应',
    text: '不是敷衍地喜欢你，而是把你的情绪、想法和小细节都认真放在心上。'
  },
  {
    icon: '❤',
    title: '稳定偏爱',
    text: '不是今天热烈、明天冷淡，而是想给你一种可以放心依赖的喜欢。'
  },
  {
    icon: '☾',
    title: '一起变好',
    text: '我想靠近你，不只是拥有你，也想和你一起把未来过得更好看一点。'
  }
]

const timeline = [
  {
    time: '刚认识的时候',
    text: '会下意识注意你，觉得你身上有种很难被忽略的吸引力。'
  },
  {
    time: '后来慢慢相处',
    text: '开始期待你的出现，也开始发现自己会在很多时刻想起你。'
  },
  {
    time: '现在',
    text: '我已经不想只停在“喜欢”这两个字上了，我想认真问你，要不要试着在一起。'
  }
]

const thinkButtonStyle = computed(() => ({
  transform: `translate(${thinkOffset.value.x}px, ${thinkOffset.value.y}px)`
}))

const chooseAnswer = (value) => {
  answer.value = value
}

const resetThinkButton = () => {
  thinkOffset.value = { x: 0, y: 0 }
}

const evadeThinkButton = () => {
  if (!canEvade.value || !choiceZone.value) {
    return
  }

  const zone = choiceZone.value.getBoundingClientRect()
  const padding = 12
  const maxX = Math.max(0, zone.width - 140 - padding * 2)
  const maxY = Math.max(0, zone.height - 56 - padding * 2)

  thinkOffset.value = {
    x: Math.round(Math.random() * maxX) - maxX / 2,
    y: Math.round(Math.random() * maxY) - maxY / 2
  }
}

const handleZoneMouseMove = (event) => {
  if (!canEvade.value || !choiceZone.value) {
    return
  }

  const zone = choiceZone.value.getBoundingClientRect()
  const pointerX = event.clientX - zone.left
  const pointerY = event.clientY - zone.top
  const buttonCenterX = zone.width / 2 + thinkOffset.value.x
  const buttonCenterY = zone.height / 2 + thinkOffset.value.y
  const distance = Math.hypot(pointerX - buttonCenterX, pointerY - buttonCenterY)

  if (distance < 90) {
    evadeThinkButton()
  }
}

onMounted(() => {
  canEvade.value = !window.matchMedia('(hover: none)').matches

  let index = 0
  typeTimer = window.setInterval(() => {
    typedText.value = introLine.slice(0, index + 1)
    index += 1

    if (index >= introLine.length) {
      window.clearInterval(typeTimer)
      introDone.value = true
    }
  }, 65)
})

onBeforeUnmount(() => {
  if (typeTimer) {
    window.clearInterval(typeTimer)
  }
})
</script>
