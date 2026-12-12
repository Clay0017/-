# -<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
<title>Драматург — конструктор пьесы</title>
<script src="https://cdn.tailwindcss.com"></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/inter@5.0.0/index.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@fontsource/playfair-display@5.0.0/index.css">
<style>
  * { -webkit-tap-highlight-color: transparent; }
  body { font-family: 'Inter', sans-serif; overscroll-behavior: none; }
  .font-serif { font-family: 'Playfair Display', serif; }
  
  .step-enter { animation: stepIn 0.4s cubic-bezier(0.16, 1, 0.3, 1); }
  @keyframes stepIn {
    from { opacity: 0; transform: translateX(30px); }
    to { opacity: 1; transform: translateX(0); }
  }
  
  .fade-in { animation: fadeIn 0.5s ease-out; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(10px); }
    to { opacity: 1; transform: translateY(0); }
  }
  
  .chip { transition: all 0.2s ease; }
  .chip:active { transform: scale(0.95); }
  .chip.selected {
    background: linear-gradient(135deg, #6366f1, #8b5cf6);
    color: white;
    border-color: transparent;
    box-shadow: 0 4px 12px rgba(99, 102, 241, 0.35);
  }
  
  .progress-fill {
    transition: width 0.5s cubic-bezier(0.16, 1, 0.3, 1);
    background: linear-gradient(90deg, #6366f1, #8b5cf6, #ec4899);
  }
  
  .bot-bubble {
    background: linear-gradient(135deg, #f3f4f6, #e9ecef);
    position: relative;
  }
  .bot-bubble::before {
    content: '';
    position: absolute;
    left: -8px;
    top: 14px;
    width: 16px;
    height: 16px;
    background: linear-gradient(135deg, #f3f4f6, #e9ecef);
    clip-path: polygon(100% 0, 100% 100%, 0 50%);
  }
  
  .btn-primary {
    background: linear-gradient(135deg, #6366f1, #8b5cf6);
    transition: all 0.2s ease;
  }
  .btn-primary:active { transform: scale(0.97); }
  .btn-primary:disabled { opacity: 0.4; pointer-events: none; }
  
  .char-card {
    transition: all 0.2s ease;
  }
  .char-card:active { transform: scale(0.98); }
  
  .script-page {
    background: linear-gradient(to bottom, #fffef7 0%, #fdfcf0 100%);
    box-shadow: 0 4px 20px rgba(0,0,0,0.08);
  }
  
  input, textarea {
    font-size: 16px !important; /* prevents iOS zoom */
  }
  
  .typing-dots span {
    animation: blink 1.4s infinite both;
    animation-delay: 0.2s;
  }
  .typing-dots span:nth-child(2) { animation-delay: 0.4s; }
  .typing-dots span:nth-child(3) { animation-delay: 0.6s; }
  @keyframes blink {
    0%, 80%, 100% { opacity: 0.3; }
    40% { opacity: 1; }
  }
  
  ::-webkit-scrollbar { width: 0; height: 0; }
</style>
</head>
<body class="bg-gradient-to-b from-slate-50 to-slate-100 min-h-screen">

<div id="app" class="max-w-md mx-auto min-h-screen flex flex-col pb-24">
  
  <!-- Header -->
  <header class="sticky top-0 z-20 bg-white/80 backdrop-blur-lg border-b border-slate-200/60 px-5 pt-5 pb-3">
    <div class="flex items-center gap-3 mb-3">
      <div class="w-10 h-10 rounded-full bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white text-xl shadow-lg shadow-indigo-500/30">
        🎭
      </div>
      <div class="flex-1">
        <h1 class="font-serif text-lg font-bold text-slate-800 leading-tight">Драматург</h1>
        <p class="text-xs text-slate-500">Конструктор пьесы</p>
      </div>
      <button id="resetBtn" class="text-xs text-slate-400 hover:text-slate-600 px-2 py-1">Сброс</button>
    </div>
    
    <!-- Progress -->
    <div class="flex items-center gap-2">
      <div class="flex-1 h-1.5 bg-slate-200 rounded-full overflow-hidden">
        <div id="progressBar" class="progress-fill h-full rounded-full" style="width: 0%"></div>
      </div>
      <span id="progressText" class="text-xs text-slate-500 font-medium tabular-nums">0/10</span>
    </div>
  </header>

  <!-- Steps container -->
  <main id="stepsContainer" class="flex-1 px-5 py-5">
    <!-- Steps will be rendered here -->
  </main>

  <!-- Navigation -->
  <footer class="fixed bottom-0 left-0 right-0 bg-white/90 backdrop-blur-lg border-t border-slate-200 px-5 py-4 z-20">
    <div class="max-w-md mx-auto flex gap-3">
      <button id="backBtn" class="px-5 py-3 rounded-xl border border-slate-200 text-slate-600 font-medium text-sm hover:bg-slate-50 transition hidden">
        ← Назад
      </button>
      <button id="nextBtn" class="btn-primary flex-1 py-3 rounded-xl text-white font-semibold text-sm shadow-lg shadow-indigo-500/20 disabled:shadow-none">
        Далее →
      </button>
    </div>
  </footer>
</div>

<script>
const steps = [
  {
    id: 'welcome',
    botMessage: 'Здравствуйте! Я — ваш помощник-драматург. Давайте вместе создадим пьесу. Я проведу вас через все этапы: от жанра до финальной развязки. Готовы начать?',
    title: 'Жанр пьесы',
    subtitle: 'Выберите основной жанр. От него зависит тон, ритм и ожидания зрителя.',
    type: 'chips',
    options: ['Трагедия', 'Комедия', 'Драма', 'Трагикомедия', 'Фарс', 'Мелодрама', 'Мюзикл', 'Мистерия'],
    field: 'genre',
    tip: '💡 Совет: жанр — это договор со зрителем. Трагедия обещает катарсис, комедия — смех и облегчение.'
  },
  {
    id: 'theme',
    botMessage: 'Отлично. Теперь определимся с темой. О чём будет ваша пьеса на глубинном уровне? Тема — это то, что зритель унесёт с собой домой.',
    title: 'Тема и идея',
    subtitle: 'Сформулируйте центральную тему в одном предложении.',
    type: 'textarea',
    field: 'theme',
    placeholder: 'Например: «Власть разрушает даже самые чистые намерения» или «Любовь сильнее социальных предрассудков»',
    tip: '💡 Совет: хорошая тема универсальна — она резонирует с каждым зрителем, независимо от эпохи.'
  },
  {
    id: 'conflict',
    botMessage: 'Без конфликта нет драмы — это аксиома. Аристотель называл конфликт «душой действия». Какой главный конфликт будет двигать вашу пьесу?',
    title: 'Основной конфликт',
    subtitle: 'Выберите тип конфликта или опишите свой.',
    type: 'chips-textarea',
    options: ['Человек vs Человек', 'Человек vs Общество', 'Человек vs Природа', 'Человек vs Судьба', 'Человек vs Сам себя', 'Человек vs Технология'],
    field: 'conflict',
    placeholder: 'Опишите суть конфликта: кто против кого и почему?',
    tip: '💡 Совет: лучшие пьесы часто сочетают внешний конфликт (сюжетный) с внутренним (психологическим).'
  },
  {
    id: 'setting',
    botMessage: 'Теперь создадим мир пьесы. Сеттинг — это не просто декорация, а среда, которая давит на героев и формирует их выбор.',
    title: 'Сеттинг',
    subtitle: 'Где и когда происходит действие?',
    type: 'setting',
    field: 'setting',
    tip: '💡 Совет: единство места и времени (как у классицистов) усиливает напряжение. Три единства: места, времени и действия.'
  },
  {
    id: 'protagonist',
    botMessage: 'Герой — это не персонаж, а функция желания. Протагонист должен хотеть чего-то так сильно, что зритель не сможет оторваться.',
    title: 'Протагонист',
    subtitle: 'Создайте главного героя. Важны все четыре параметра.',
    type: 'character',
    field: 'protagonist',
    tip: '💡 Совет: у героя должны быть: 1) осознанная цель, 2) скрытая потребность, 3) трагический изъян (гамартия), 4) ставка, которая растёт.'
  },
  {
    id: 'antagonist',
    botMessage: 'Антагонист — это не злодей, а сила, противостоящая герою. Лучший антагонист считает себя героем собственной истории.',
    title: 'Антагонист',
    subtitle: 'Создайте главного оппонента.',
    type: 'character',
    field: 'antagonist',
    tip: '💡 Совет: антагонист должен быть не слабее героя. Чем сильнее сопротивление — тем ценнее победа (или поражение).'
  },
  {
    id: 'structure',
    botMessage: 'Структура — это скелет пьесы. Классическая пятиактная структура Шекспира или трёхактная по Снайдеру — выберите то, что ближе вашей истории.',
    title: 'Структура',
    subtitle: 'Сколько актов будет в пьесе?',
    type: 'structure',
    field: 'structure',
    tip: '💡 Совет: 3 акта — экспозиция/конфликт/развязка. 5 актов (Шекспир): завязка → нарастание → кульминация → спад → развязка.'
  },
  {
    id: 'inciting',
    botMessage: 'Завязка (inciting incident) — это момент, который нарушает равновесие мира героя. После него возврата нет. Это «точка невозврата».',
    title: 'Завязка',
    subtitle: 'Что запускает историю? Какое событие выводит героя из привычного мира?',
    type: 'textarea',
    field: 'inciting',
    placeholder: 'Опишите событие, которое запускает основной конфликт...',
    tip: '💡 Совет: завязка должна произойти в первые 10-15% пьесы. Чем неожиданнее — тем сильнее крючок.'
  },
  {
    id: 'climax',
    botMessage: 'Кульминация — момент истины. Герой сталкивается со своим главным страхом или выбором. Здесь раскрывается тема пьесы.',
    title: 'Кульминация',
    subtitle: 'Опишите высшую точку напряжения. Что стоит на кону?',
    type: 'textarea',
    field: 'climax',
    placeholder: 'Момент, когда герой делает невозможный выбор или сталкивается с истиной...',
    tip: '💡 Совет: в кульминации герой должен измениться. Если к концу он тот же, что в начале — история не состоялась.'
  },
  {
    id: 'resolution',
    botMessage: 'Развязка — это новый баланс. Мир уже не будет прежним. Чем сильнее изменился герой — тем мощнее финал.',
    title: 'Развязка',
    subtitle: 'Чем заканчивается история? Как изменился герой и мир вокруг?',
    type: 'textarea',
    field: 'resolution',
    placeholder: 'Опишите финал: что получил или потерял герой, какой урок извлёк зритель...',
    tip: '💡 Совет: избегайте deus ex machina (бог из машины). Развязка должна вырасти из действий героя, а не из случайности.'
  }
];

let currentStep = 0;
const data = {};

const container = document.getElementById('stepsContainer');
const nextBtn = document.getElementById('nextBtn');
const backBtn = document.getElementById('backBtn');
const progressBar = document.getElementById('progressBar');
const progressText = document.getElementById('progressText');
const resetBtn = document.getElementById('resetBtn');

function updateProgress() {
  const pct = (currentStep / steps.length) * 100;
  progressBar.style.width = pct + '%';
  progressText.textContent = `${currentStep}/${steps.length}`;
}

function renderStep() {
  updateProgress();
  
  if (currentStep >= steps.length) {
    renderScript();
    return;
  }
  
  const step = steps[currentStep];
  backBtn.classList.toggle('hidden', currentStep === 0);
  nextBtn.textContent = currentStep === steps.length - 1 ? 'Создать пьесу ✨' : 'Далее →';
  
  let inputHTML = '';
  
  if (step.type === 'chips') {
    inputHTML = `
      <div class="flex flex-wrap gap-2 mt-4">
        ${step.options.map(opt => `
          <button class="chip px-4 py-2 rounded-full border border-slate-200 bg-white text-sm text-slate-700 hover:border-indigo-300" data-value="${opt}">${opt}</button>
        `).join('')}
      </div>
    `;
  } else if (step.type === 'textarea') {
    inputHTML = `
      <textarea id="stepInput" class="w-full mt-4 p-4 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100 resize-none" rows="5" placeholder="${step.placeholder}">${data[step.field] || ''}</textarea>
    `;
  } else if (step.type === 'chips-textarea') {
    inputHTML = `
      <div class="flex flex-wrap gap-2 mt-4">
        ${step.options.map(opt => `
          <button class="chip px-3 py-1.5 rounded-full border border-slate-200 bg-white text-xs text-slate-700 hover:border-indigo-300" data-value="${opt}">${opt}</button>
        `).join('')}
      </div>
      <textarea id="stepInput" class="w-full mt-3 p-4 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400 focus:ring-2 focus:ring-indigo-100 resize-none" rows="4" placeholder="${step.placeholder}">${data[step.field] || ''}</textarea>
    `;
  } else if (step.type === 'setting') {
    const s = data[step.field] || {};
    inputHTML = `
      <div class="space-y-3 mt-4">
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Эпоха / Время</label>
          <input id="settingTime" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Например: наши дни, XIX век, недалёкое будущее..." value="${s.time || ''}">
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Место действия</label>
          <input id="settingPlace" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Например: закрытый загородный дом, вокзал, квартира..." value="${s.place || ''}">
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Атмосфера</label>
          <input id="settingMood" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Например: гнетущая, напряжённая, ностальгическая..." value="${s.mood || ''}">
        </div>
      </div>
    `;
  } else if (step.type === 'character') {
    const c = data[step.field] || {};
    inputHTML = `
      <div class="space-y-3 mt-4">
        <div class="grid grid-cols-2 gap-3">
          <div>
            <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Имя</label>
            <input id="charName" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Имя героя" value="${c.name || ''}">
          </div>
          <div>
            <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Возраст</label>
            <input id="charAge" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="30" value="${c.age || ''}">
          </div>
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Главная черта характера</label>
          <input id="charTrait" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Например: упрямый идеалист" value="${c.trait || ''}">
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Осознанная цель (чего хочет)</label>
          <input id="charGoal" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Чего герой сознательно добивается?" value="${c.goal || ''}">
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Скрытая потребность (в чём нуждается на самом деле)</label>
          <input id="charNeed" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Чего герой не осознаёт, но ему это нужно" value="${c.need || ''}">
        </div>
        <div>
          <label class="text-xs font-medium text-slate-500 uppercase tracking-wide">Трагический изъян (гамартия)</label>
          <input id="charFlaw" class="w-full mt-1 p-3 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400" placeholder="Слабость, которая его погубит или спасёт" value="${c.flaw || ''}">
        </div>
      </div>
    `;
  } else if (step.type === 'structure') {
    const sel = data[step.field] || '3';
    inputHTML = `
      <div class="grid grid-cols-2 gap-3 mt-4">
        ${[
          {v:'3', t:'3 акта', d:'Классическая', s:'Завязка → Конфликт → Развязка'},
          {v:'5', t:'5 актов', d:'Шекспировская', s:'По классической модели'},
          {v:'1', t:'1 акт', d:'Моноспектакль', s:'Короткая форма'},
          {v:'custom', t:'Своя', d:'Эксперимент', s:'Опишите сами'}
        ].map(o => `
          <button class="chip p-4 rounded-xl border border-slate-200 bg-white text-left hover:border-indigo-300" data-value="${o.v}">
            <div class="font-semibold text-slate-800">${o.t}</div>
            <div class="text-xs text-slate-500 mt-0.5">${o.d}</div>
            <div class="text-xs text-slate-400 mt-1">${o.s}</div>
          </button>
        `).join('')}
      </div>
      <div id="customStructure" class="mt-3 hidden">
        <textarea id="stepInput" class="w-full p-4 rounded-xl border border-slate-200 bg-white text-slate-800 placeholder-slate-400 focus:outline-none focus:border-indigo-400 resize-none" rows="3" placeholder="Опишите свою структуру...">${data.customStructure || ''}</textarea>
      </div>
    `;
  }
  
  container.innerHTML = `
    <div class="step-enter">
      <!-- Bot message -->
      <div class="flex gap-3 mb-5">
        <div class="w-9 h-9 rounded-full bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white text-base flex-shrink-0 shadow-md shadow-indigo-500/20">
          🎭
        </div>
        <div class="flex-1 bot-bubble rounded-2xl rounded-tl-sm px-4 py-3 text-sm text-slate-700 leading-relaxed">
          ${step.botMessage}
        </div>
      </div>
      
      <!-- Step title -->
      <div class="mb-1">
        <div class="text-xs font-semibold text-indigo-500 uppercase tracking-wider">Шаг ${currentStep + 1} из ${steps.length}</div>
        <h2 class="font-serif text-2xl font-bold text-slate-800 mt-1">${step.title}</h2>
        <p class="text-sm text-slate-500 mt-1">${step.subtitle}</p>
      </div>
      
      <!-- Input -->
      ${inputHTML}
      
      <!-- Tip -->
      ${step.tip ? `
        <div class="mt-5 p-3 rounded-xl bg-amber-50 border border-amber-100">
          <p class="text-xs text-amber-900 leading-relaxed">${step.tip}</p>
        </div>
      ` : ''}
    </div>
  `;
  
  attachHandlers(step);
  validateStep();
}

function attachHandlers(step) {
  // Chips
  container.querySelectorAll('.chip').forEach(chip => {
    chip.addEventListener('click', () => {
      const val = chip.dataset.value;
      
      if (step.type === 'chips') {
        container.querySelectorAll('.chip').forEach(c => c.classList.remove('selected'));
        chip.classList.add('selected');
        data[step.field] = val;
      } else if (step.type === 'chips-textarea') {
        // toggle
        chip.classList.toggle('selected');
        const selected = [...container.querySelectorAll('.chip.selected')].map(c => c.dataset.value);
        data[step.field] = selected.join(', ');
      } else if (step.type === 'structure') {
        container.querySelectorAll('.chip').forEach(c => c.classList.remove('selected'));
        chip.classList.add('selected');
        data[step.field] = val;
        const customDiv = document.getElementById('customStructure');
        if (val === 'custom') {
          customDiv.classList.remove('hidden');
        } else {
          customDiv.classList.add('hidden');
        }
      }
      validateStep();
    });
  });
  
  // Text inputs
  const textarea = document.getElementById('stepInput');
  if (textarea) {
    textarea.addEventListener('input', () => {
      data[step.field] = textarea.value;
      validateStep();
    });
  }
  
  // Setting inputs
  ['settingTime', 'settingPlace', 'settingMood'].forEach(id => {
    const el = document.getElementById(id);
    if (el) {
      el.addEventListener('input', () => {
        data[step.field] = {
          time: document.getElementById('settingTime').value,
          place: document.getElementById('settingPlace').value,
          mood: document.getElementById('settingMood').value
        };
        validateStep();
      });
    }
  });
  
  // Character inputs
  ['charName', 'charAge', 'charTrait', 'charGoal', 'charNeed', 'charFlaw'].forEach(id => {
    const el = document.getElementById(id);
    if (el) {
      el.addEventListener('input', () => {
        data[step.field] = {
          name: document.getElementById('charName').value,
          age: document.getElementById('charAge').value,
          trait: document.getElementById('charTrait').value,
          goal: document.getElementById('charGoal').value,
          need: document.getElementById('charNeed').value,
          flaw: document.getElementById('charFlaw').value
        };
        validateStep();
      });
    }
  });
}

function validateStep() {
  const step = steps[currentStep];
  let valid = false;
  const val = data[step.field];
  
  if (step.type === 'chips') {
    valid = !!val;
  } else if (step.type === 'textarea') {
    valid = val && val.trim().length > 5;
  } else if (step.type === 'chips-textarea') {
    valid = val && val.trim().length > 0;
  } else if (step.type === 'setting') {
    valid = val && val.time && val.place;
  } else if (step.type === 'character') {
    valid = val && val.name && val.trait && val.goal;
  } else if (step.type === 'structure') {
    valid = !!val;
  }
  
  nextBtn.disabled = !valid;
}

function renderScript() {
  backBtn.classList.remove('hidden');
  nextBtn.textContent = '🏠 Начать заново';
  nextBtn.disabled = false;
  progressBar.style.width = '100%';
  progressText.textContent = `${steps.length}/${steps.length}`;
  
  const s = data.setting || {};
  const p = data.protagonist || {};
  const a = data.antagonist || {};
  const structLabel = {'3':'Трёхактная','5':'Пятиактная','1':'Одноактная','custom':'Авторская'}[data.structure] || 'Трёхактная';
  
  const scriptHTML = `
    <div class="step-enter">
      <div class="flex gap-3 mb-5">
        <div class="w-9 h-9 rounded-full bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center text-white text-base flex-shrink-0 shadow-md">
          🎭
        </div>
        <div class="flex-1 bot-bubble rounded-2xl rounded-tl-sm px-4 py-3 text-sm text-slate-700 leading-relaxed">
          Поздравляю! Ваша пьеса готова. Ниже — синопсис и структура, которые можно использовать как основу для написания диалогов и ремарок. Сохраните или скопируйте текст.
        </div>
      </div>
      
      <div class="script-page rounded-2xl p-6 mb-4">
        <div class="text-center mb-6 pb-4 border-b border-amber-200/60">
          <div class="text-xs uppercase tracking-[0.3em] text-amber-700/70 mb-2">Пьеса</div>
          <h2 class="font-serif text-2xl font-bold text-slate-800 italic">«${p.name || 'Герой'}»</h2>
          <div class="text-xs text-slate-500 mt-2">${data.genre} · ${structLabel} структура</div>
        </div>
        
        <section class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-indigo-600 mb-2">Действующие лица</h3>
          <div class="space-y-2 text-sm">
            <div class="p-3 bg-white/60 rounded-lg border border-slate-100">
              <div class="font-semibold text-slate-800">${p.name || '—'} <span class="text-slate-400 font-normal">, ${p.age || '—'} лет</span></div>
              <div class="text-xs text-slate-600 mt-1"><span class="text-indigo-500">Протагонист.</span> ${p.trait || ''}. Цель: ${p.goal || '—'}. ${p.need ? 'Скрытая потребность: ' + p.need + '.' : ''} ${p.flaw ? 'Изъян: ' + p.flaw + '.' : ''}</div>
            </div>
            <div class="p-3 bg-white/60 rounded-lg border border-slate-100">
              <div class="font-semibold text-slate-800">${a.name || '—'} <span class="text-slate-400 font-normal">, ${a.age || '—'} лет</span></div>
              <div class="text-xs text-slate-600 mt-1"><span class="text-rose-500">Антагонист.</span> ${a.trait || ''}. Цель: ${a.goal || '—'}. ${a.need ? 'Скрытая потребность: ' + a.need + '.' : ''} ${a.flaw ? 'Изъян: ' + a.flaw + '.' : ''}</div>
            </div>
          </div>
        </section>
        
        <section class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-indigo-600 mb-2">Мир пьесы</h3>
          <div class="p-3 bg-white/60 rounded-lg border border-slate-100 text-sm text-slate-700">
            <div><span class="text-slate-400">Время:</span> ${s.time || '—'}</div>
            <div><span class="text-slate-400">Место:</span> ${s.place || '—'}</div>
            ${s.mood ? `<div><span class="text-slate-400">Атмосфера:</span> ${s.mood}</div>` : ''}
          </div>
        </section>
        
        <section class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-indigo-600 mb-2">Тема и конфликт</h3>
          <div class="p-3 bg-white/60 rounded-lg border border-slate-100 text-sm text-slate-700 space-y-2">
            <div><span class="text-slate-400">Тема:</span> ${data.theme || '—'}</div>
            <div><span class="text-slate-400">Конфликт:</span> ${data.conflict || '—'}</div>
          </div>
        </section>
        
        <section class="mb-5">
          <h3 class="text-xs font-bold uppercase tracking-wider text-indigo-600 mb-2">Структура (${structLabel})</h3>
          <div class="space-y-3">
            <div class="p-3 bg-white/60 rounded-lg border-l-4 border-emerald-400">
              <div class="text-xs font-bold text-emerald-600 uppercase tracking-wider">Экспозиция / Завязка</div>
              <div class="text-sm text-slate-700 mt-1">${data.inciting || '—'}</div>
            </div>
            <div class="p-3 bg-white/60 rounded-lg border-l-4 border-amber-400">
              <div class="text-xs font-bold text-amber-600 uppercase tracking-wider">Нарастание действия</div>
              <div class="text-sm text-slate-700 mt-1 italic">Здесь развиваются препятствия, растёт напряжение, герой делает попытки достичь цели.</div>
            </div>
            <div class="p-3 bg-white/60 rounded-lg border-l-4 border-rose-500">
              <div class="text-xs font-bold text-rose-600 uppercase tracking-wider">Кульминация</div>
              <div class="text-sm text-slate-700 mt-1">${data.climax || '—'}</div>
            </div>
            <div class="p-3 bg-white/60 rounded-lg border-l-4 border-indigo-400">
              <div class="text-xs font-bold text-indigo-600 uppercase tracking-wider">Развязка</div>
              <div class="text-sm text-slate-700 mt-1">${data.resolution || '—'}</div>
            </div>
          </div>
        </section>
        
        <div class="text-center pt-4 border-t border-amber-200/60">
          <div class="text-xs text-slate-400 italic">— Конец синопсиса —</div>
        </div>
      </div>
      
      <div class="grid grid-cols-2 gap-3">
        <button id="copyBtn" class="py-3 rounded-xl bg-white border border-slate-200 text-slate-700 font-medium text-sm hover:bg-slate-50 flex items-center justify-center gap-2">
          📋 Копировать
        </button>
        <button id="downloadBtn" class="py-3 rounded-xl bg-white border border-slate-200 text-slate-700 font-medium text-sm hover:bg-slate-50 flex items-center justify-center gap-2">
          💾 Скачать .txt
        </button>
      </div>
      
      <div class="mt-5 p-4 rounded-xl bg-gradient-to-br from-indigo-50 to-purple-50 border border-indigo-100">
        <div class="text-xs font-bold text-indigo-700 uppercase tracking-wider mb-2">📚 Что дальше?</div>
        <ul class="text-xs text-slate-700 space-y-1.5 leading-relaxed">
          <li>• Распишите каждую сцену отдельно: цель сцены, конфликт внутри сцены, поворот</li>
          <li>• Напишите диалоги — каждый герой должен говорить своим языком</li>
          <li>• Добавьте ремарки: они раскрывают подтекст, а не дублируют слова</li>
          <li>• Перечитайте вслух — пьеса живёт, когда её произносят</li>
        </ul>
      </div>
    </div>
  `;
  
  container.innerHTML = scriptHTML;
  
  document.getElementById('copyBtn').addEventListener('click', () => {
    const text = buildPlainText();
    navigator.clipboard.writeText(text).then(() => {
      const btn = document.getElementById('copyBtn');
      btn.textContent = '✓ Скопировано';
      setTimeout(() => btn.innerHTML = '📋 Копировать', 1500);
    });
  });
  
  document.getElementById('downloadBtn').addEventListener('click', () => {
    const text = buildPlainText();
    const blob = new Blob([text], {type: 'text/plain;charset=utf-8'});
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `pyesa_${(data.protagonist?.name || 'draft').toLowerCase()}.txt`;
    a.click();
    URL.revokeObjectURL(url);
  });
}

function buildPlainText() {
  const s = data.setting || {};
  const p = data.protagonist || {};
  const a = data.antagonist || {};
  const structLabel = {'3':'Трёхактная','5':'Пятиактная','1':'Одноактная','custom':'Авторская'}[data.structure] || 'Трёхактная';
  
  return `ПЬЕСА: "${p.name || 'Герой'}"
Жанр: ${data.genre}
Структура: ${structLabel}

═══════════════════════════════
ДЕЙСТВУЮЩИЕ ЛИЦА
═══════════════════════════════

${p.name || '—'}, ${p.age || '—'} лет — Протагонист
${p.trait ? 'Характер: ' + p.trait : ''}
${p.goal ? 'Цель: ' + p.goal : ''}
${p.need ? 'Скрытая потребность: ' + p.need : ''}
${p.flaw ? 'Изъян: ' + p.flaw : ''}

${a.name || '—'}, ${a.age || '—'} лет — Антагонист
${a.trait ? 'Характер: ' + a.trait : ''}
${a.goal ? 'Цель: ' + a.goal : ''}
${a.need ? 'Скрытая потребность: ' + a.need : ''}
${a.flaw ? 'Изъян: ' + a.flaw : ''}

═══════════════════════════════
МИР ПЬЕСЫ
═══════════════════════════════
Время: ${s.time || '—'}
Место: ${s.place || '—'}
${s.mood ? 'Атмосфера: ' + s.mood : ''}

═══════════════════════════════
ТЕМА И КОНФЛИКТ
═══════════════════════════════
Тема: ${data.theme || '—'}
Конфликт: ${data.conflict || '—'}

═══════════════════════════════
СТРУКТУРА
═══════════════════════════════

[ЭКСПОЗИЦИЯ / ЗАВЯЗКА]
${data.inciting || '—'}

[НАРАСТАНИЕ ДЕЙСТВИЯ]
(Развитие препятствий и нарастание напряжения)

[КУЛЬМИНАЦИЯ]
${data.climax || '—'}

[РАЗВЯЗКА]
${data.resolution || '—'}

═══════════════════════════════
`;
}

nextBtn.addEventListener('click', () => {
  if (currentStep >= steps.length) {
    // Reset
    currentStep = 0;
    Object.keys(data).forEach(k => delete data[k]);
    renderStep();
    return;
  }
  currentStep++;
  renderStep();
  window.scrollTo({top: 0, behavior: 'smooth'});
});

backBtn.addEventListener('click', () => {
  if (currentStep > 0) {
    currentStep--;
    renderStep();
    window.scrollTo({top: 0, behavior: 'smooth'});
  }
});

resetBtn.addEventListener('click', () => {
  if (confirm('Сбросить все данные и начать заново?')) {
    currentStep = 0;
    Object.keys(data).forEach(k => delete data[k]);
    renderStep();
  }
});

renderStep();
</script>

</body>
</html>
