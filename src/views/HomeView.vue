<script setup>
import { computed, nextTick, ref } from 'vue'
import { dedication, questions } from '../questions'

const screen = ref('start')
const index = ref(0)
const selected = ref(null)
const score = ref(0)
const heading = ref(null)
const nextButton = ref(null)
const enteredCode = ref('')
const codeError = ref(false)
const question = computed(() => questions[index.value])
const lastQuestion = computed(() => index.value === questions.length - 1)

async function start() {
  enteredCode.value = ''
  codeError.value = false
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
    screen.value = 'reveal'
  } else {
    index.value++
    selected.value = null
  }
  await nextTick()
  heading.value.focus()
}

async function reveal() {
  if (!/^0?2\s*\/\s*0?2\s*\/\s*2007$/.test(enteredCode.value.trim())) {
    codeError.value = true
    return
  }

  enteredCode.value = ''
  screen.value = 'result'
  await nextTick()
  heading.value.focus()
}
</script>

<template>
  <main class="page">
    <div class="scene-frame" aria-hidden="true"></div>
    <section class="quiz" aria-label="Quiz de amistad" :data-screen="screen">
      <header v-if="screen === 'question'" class="progress-area">
        <p class="question-count">Pregunta {{ index + 1 }} de {{ questions.length }}</p>
        <progress :value="index + 1" :max="questions.length" aria-label="Progreso del quiz"></progress>
      </header>

      <section v-if="screen === 'start'" class="cover">
        <div class="seal" aria-hidden="true"><span>♡</span></div>
        <p class="eyebrow">Para mi mejor amiga, Ale</p>
        <h1>Un quiz sobre<br /><em>nosotras.</em></h1>
        <div class="ornament" aria-hidden="true">◆</div>
        <p class="intro">¿Cuánto te acuerdas de nuestras aventuras? Responde {{ questions.length }} preguntas y descubre el mensaje que te dejé al final.</p>
        <button class="primary" type="button" @click="start">
          Empezar el quiz <span aria-hidden="true">→</span>
        </button>
      </section>

      <section v-else-if="screen === 'question'" class="question-sheet" :data-color="question.color" :key="'question-' + index">
        <div class="question-arch" aria-hidden="true"><span>♡</span></div>
        <div class="question-paper">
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
              {{ option }}
            </button>
          </div>
          <div v-if="selected !== null" class="answer">
            <p id="answer-note" class="feedback">
              <strong>{{ selected === question.correct ? '¡Acertaste!' : 'La respuesta era «' + question.options[question.correct] + '».' }}</strong>
              {{ question.note }}
            </p>
            <button ref="nextButton" class="primary" type="button" aria-describedby="answer-note" @click="advance">
              {{ lastQuestion ? 'Ir a la sorpresa' : 'Siguiente pregunta' }} <span aria-hidden="true">→</span>
            </button>
          </div>
        </div>
      </section>

      <section v-else-if="screen === 'reveal'" class="cover reveal">
        <div class="seal" aria-hidden="true"><span>♡</span></div>
        <h1 ref="heading" tabindex="-1">Una última<br /><em>sorpresa.</em></h1>
        <div class="ornament" aria-hidden="true">◆</div>
        <p class="intro">Hay algo que quería decirte después de recordar todas estas historias.</p>
        <form class="letter-lock" @submit.prevent="reveal">
          <label for="letter-code">Clave de la carta</label>
          <p id="code-hint">La fecha de tu cumpleaños</p>
          <input
            id="letter-code"
            v-model="enteredCode"
            type="text"
            autocomplete="off"
            :aria-describedby="codeError ? 'code-hint code-error' : 'code-hint'"
            :aria-invalid="codeError"
            @input="codeError = false"
          />
          <p v-if="codeError" id="code-error" role="alert">Esa clave no coincide. Inténtalo otra vez.</p>
          <button class="primary" type="submit">
            Abrir mi carta <span aria-hidden="true">✧</span>
          </button>
        </form>
      </section>

      <section v-else class="paper letter">
        <div class="seal letter-seal" aria-hidden="true"><span>♡</span></div>
        <h1 ref="heading" tabindex="-1">Para ti, <em>Ale.</em></h1>
        <div class="ornament" aria-hidden="true">◆</div>
        <div class="dedication">
          <p v-for="paragraph in dedication" :key="paragraph">{{ paragraph }}</p>
        </div>
        <p class="score">{{ score }} de {{ questions.length }} aciertos</p>
        <button class="primary" type="button" @click="start">
          Volver a jugar <span aria-hidden="true">↻</span>
        </button>
      </section>
    </section>
  </main>
</template>
