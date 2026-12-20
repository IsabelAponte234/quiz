<script setup>
import { computed, nextTick, ref } from 'vue'
import { dedication, questions } from '../questions'

const screen = ref('start')
const index = ref(0)
const selected = ref(null)
const score = ref(0)
const heading = ref(null)
const nextButton = ref(null)
const question = computed(() => questions[index.value])
const lastQuestion = computed(() => index.value === questions.length - 1)

async function start() {
  index.value = 0
  score.value = 0
  selected.value = null
  screen.value = 'question'
  await nextTick()
  heading.value.focus()
}

async function answer(optionIndex) {
  if (selected.value !== null) return

  selected.value = optionIndex
  if (optionIndex === question.value.correct) score.value++
  await nextTick()
  nextButton.value.focus()
}

async function advance() {
  if (lastQuestion.value) {
    screen.value = 'result'
  } else {
    index.value++
    selected.value = null
  }
  await nextTick()
  heading.value.focus()
}
</script>

<template>
  <main class="page">
    <section class="quiz" aria-label="Quiz de amistad">
      <header class="quiz-header">
        <span class="brand"><span aria-hidden="true">♡</span> Para mi mejor amiga</span>
        <span v-if="screen === 'question'" class="count">{{ index + 1 }} / {{ questions.length }}</span>
        <span v-else class="header-star" aria-hidden="true">✦</span>
      </header>

      <section v-if="screen === 'start'" class="cover">
        <div class="cover-copy">
          <h1>Un quiz sobre <em>nosotras.</em></h1>
          <p>¿Cuánto te acuerdas de nuestras aventuras? Responde {{ questions.length }} preguntas y descubre el mensaje que te dejé al final.</p>
          <button class="primary" type="button" @click="start">
            Empezar el quiz <span aria-hidden="true">→</span>
          </button>
        </div>
        <div class="postcard" aria-hidden="true">
          <div class="stamp">
            <span class="stamp-star star-top">✧</span>
            <span class="stamp-heart">♡</span>
            <span class="stamp-star star-bottom">✦</span>
          </div>
        </div>
      </section>

      <section v-else-if="screen === 'question'" class="inner">
        <progress :value="index + 1" :max="questions.length" aria-label="Progreso del quiz"></progress>
        <h1 ref="heading" class="question-title" tabindex="-1">{{ question.text }}</h1>
        <div class="options">
          <button
            v-for="(option, optionIndex) in question.options"
            :key="option"
            class="option"
            :class="{
              correct: selected !== null && optionIndex === question.correct,
              missed: selected === optionIndex && optionIndex !== question.correct,
            }"
            :disabled="selected !== null"
            type="button"
            @click="answer(optionIndex)"
          >
            <span class="option-letter" aria-hidden="true">{{ String.fromCharCode(65 + optionIndex) }}</span>
            {{ option }}
          </button>
        </div>
        <div v-if="selected !== null" class="answer">
          <p id="answer-note" class="feedback">
            <strong>{{ selected === question.correct ? '¡Acertaste!' : 'La respuesta era «' + question.options[question.correct] + '».' }}</strong>
            {{ question.note }}
          </p>
          <button ref="nextButton" class="primary" type="button" aria-describedby="answer-note" @click="advance">
            {{ lastQuestion ? 'Ver mi sorpresa' : 'Siguiente pregunta' }} <span aria-hidden="true">→</span>
          </button>
        </div>
      </section>

      <section v-else class="inner result">
        <span class="result-heart" aria-hidden="true">♡</span>
        <h1 ref="heading" tabindex="-1">Para ti, <em>amiga.</em></h1>
        <p class="score">{{ score }} de {{ questions.length }} aciertos</p>
        <p class="dedication">{{ dedication }}</p>
        <button class="primary" type="button" @click="start">Volver a jugar <span aria-hidden="true">↻</span></button>
      </section>
    </section>
  </main>
</template>
