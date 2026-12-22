<script setup>
import { computed, nextTick, onBeforeUnmount, ref } from 'vue'
import { dedication, questions } from '../questions'

const screen = ref('start')
const index = ref(0)
const selected = ref(null)
const score = ref(0)
const heading = ref(null)
const nextButton = ref(null)
const letterContent = ref(null)
const letterReading = ref(null)
const enteredCode = ref('')
const codeError = ref(false)
const question = computed(() => questions[index.value])
const lastQuestion = computed(() => index.value === questions.length - 1)

let letterObserver

function stopLetterObserver() {
  letterObserver?.disconnect()
  letterObserver = undefined
}

onBeforeUnmount(stopLetterObserver)

function showParagraphsOnScroll() {
  if (typeof IntersectionObserver === 'undefined') return

  letterObserver = new IntersectionObserver((entries, observer) => {
    for (const { target, isIntersecting } of entries) {
      if (!isIntersecting) continue
      target.classList.remove('letter-paragraph-pending')
      observer.unobserve(target)
    }
  }, { root: letterReading.value, threshold: 0.12 })

  for (const paragraph of letterContent.value.querySelectorAll('p')) {
    paragraph.classList.add('letter-paragraph-pending')
    letterObserver.observe(paragraph)
  }
}

async function start() {
  stopLetterObserver()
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
  heading.value.focus({ preventScroll: true })
  showParagraphsOnScroll()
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

      <section v-else class="mail-scene" :class="{ 'mail-open': screen === 'result' }">
        <header v-if="screen === 'reveal'" class="mail-intro">
          <h1 ref="heading" tabindex="-1">Para Alexandra</h1>
          <p>¡Felicidades por llegar al final! ¿Quieres abrir la carta que te dejé?</p>
        </header>

        <div class="mail-envelope">
          <div class="mail-back" aria-hidden="true"></div>
          <div class="mail-flap" aria-hidden="true"></div>
          <div class="mail-front" aria-hidden="true"></div>

          <div v-if="screen === 'reveal'" class="mail-ornaments" aria-hidden="true">
            <span>✧</span><span>✧</span>
          </div>
          <div class="mail-owl" aria-hidden="true"></div>

          <form v-if="screen === 'reveal'" class="mail-lock" @submit.prevent="reveal">
            <input
              v-model="enteredCode"
              type="text"
              autocomplete="off"
              aria-label="Clave de la carta"
              :aria-describedby="codeError ? 'code-hint code-error' : 'code-hint'"
              :aria-invalid="codeError"
              @input="codeError = false"
            />
            <button type="submit" aria-label="Abrir mi carta">→</button>
          </form>

          <article v-if="screen === 'result'" class="letter" aria-labelledby="letter-title">
            <span class="letter-postmark" aria-hidden="true"><span class="mail-moon"></span></span>
            <div ref="letterReading" class="letter-reading" tabindex="0" role="region" aria-label="Mensaje de la carta">
              <h1 id="letter-title" ref="heading" tabindex="-1">Hola, <em>Alexandra.</em></h1>
              <div class="ornament" aria-hidden="true">◆</div>
              <div ref="letterContent" class="dedication">
                <p v-for="paragraph in dedication" :key="paragraph">{{ paragraph }}</p>
              </div>
              <p class="score">{{ score }} de {{ questions.length }} aciertos</p>
              <button class="primary" type="button" @click="start">
                Volver a jugar <span aria-hidden="true">↻</span>
              </button>
            </div>
          </article>
        </div>

        <div v-if="screen === 'reveal'" class="mail-hints">
          <p id="code-hint">La fecha de tu cumpleaños</p>
          <p v-if="codeError" id="code-error" role="alert">Esa clave no coincide. Inténtalo otra vez.</p>
        </div>
      </section>
    </section>
  </main>
</template>
