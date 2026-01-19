<html lang="th" class="h-full">
 <head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>คณิตศาสตร์การเงิน ป.5</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="/_sdk/element_sdk.js"></script>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@300;400;500;600;700&amp;display=swap" rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
      font-family: 'Kanit', sans-serif;
    }
    
    @keyframes bounce-coin {
      0%, 100% { transform: translateY(0); }
      50% { transform: translateY(-10px); }
    }
    
    @keyframes sparkle {
      0%, 100% { opacity: 1; transform: scale(1); }
      50% { opacity: 0.5; transform: scale(1.2); }
    }
    
    @keyframes slide-in {
      from { opacity: 0; transform: translateX(-20px); }
      to { opacity: 1; transform: translateX(0); }
    }
    
    .animate-bounce-coin {
      animation: bounce-coin 2s ease-in-out infinite;
    }
    
    .animate-sparkle {
      animation: sparkle 1.5s ease-in-out infinite;
    }
    
    .animate-slide-in {
      animation: slide-in 0.5s ease-out;
    }
    
    .coin-shadow {
      box-shadow: 0 4px 15px rgba(234, 179, 8, 0.4);
    }
    
    .card-gradient {
      background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
    }
    
    .success-gradient {
      background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%);
    }
    
    .error-gradient {
      background: linear-gradient(135deg, #fee2e2 0%, #fecaca 100%);
    }
  </style>
  <style>@view-transition { navigation: auto; }</style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
 </head>
 <body class="h-full">
  <div id="app-container" class="h-full overflow-auto" style="background: linear-gradient(180deg, #fef9c3 0%, #fef08a 50%, #facc15 100%);"><!-- Header -->
   <header class="text-center py-6 px-4">
    <div class="flex justify-center items-center gap-3 mb-2"><span class="text-4xl animate-bounce-coin">💰</span>
     <h1 id="main-title" class="text-3xl md:text-4xl font-bold" style="color: #92400e;">คณิตศาสตร์การเงิน ป.5</h1><span class="text-4xl animate-bounce-coin" style="animation-delay: 0.5s;">🪙</span>
    </div>
    <p id="encouragement" class="text-lg" style="color: #a16207;">สู้ๆ นะคะ! มาเรียนรู้เรื่องเงินกันเถอะ</p>
   </header><!-- Score Display -->
   <div class="flex justify-center gap-4 px-4 mb-6">
    <div class="px-6 py-3 rounded-2xl shadow-lg" style="background: #ffffff;"><span class="text-sm" style="color: #92400e;">คะแนน</span>
     <p id="score" class="text-2xl font-bold" style="color: #15803d;">0</p>
    </div>
    <div class="px-6 py-3 rounded-2xl shadow-lg" style="background: #ffffff;"><span class="text-sm" style="color: #92400e;">ข้อที่</span>
     <p id="question-num" class="text-2xl font-bold" style="color: #0369a1;">1</p>
    </div>
   </div><!-- Main Content -->
   <main class="px-4 pb-8 max-w-2xl mx-auto"><!-- Topic Selection -->
    <div id="topic-selection" class="card-gradient rounded-3xl p-6 shadow-xl mb-6 animate-slide-in">
     <h2 class="text-xl font-semibold mb-4 text-center" style="color: #92400e;">🎯 เลือกหัวข้อที่ต้องการฝึก</h2>
     <div class="grid grid-cols-1 md:grid-cols-2 gap-4"><button onclick="selectTopic('addition')" class="topic-btn p-4 rounded-2xl text-left transition-all hover:scale-105 shadow-md" style="background: #ffffff;"> <span class="text-3xl mb-2 block">➕</span> <span class="font-semibold" style="color: #92400e;">การบวกเงิน</span> <p class="text-sm mt-1" style="color: #a16207;">ฝึกบวกจำนวนเงินต่างๆ</p></button> <button onclick="selectTopic('subtraction')" class="topic-btn p-4 rounded-2xl text-left transition-all hover:scale-105 shadow-md" style="background: #ffffff;"> <span class="text-3xl mb-2 block">➖</span> <span class="font-semibold" style="color: #92400e;">การลบเงิน (ทอนเงิน)</span> <p class="text-sm mt-1" style="color: #a16207;">ฝึกคำนวณเงินทอน</p></button> <button onclick="selectTopic('multiplication')" class="topic-btn p-4 rounded-2xl text-left transition-all hover:scale-105 shadow-md" style="background: #ffffff;"> <span class="text-3xl mb-2 block">✖️</span> <span class="font-semibold" style="color: #92400e;">การคูณเงิน</span> <p class="text-sm mt-1" style="color: #a16207;">ซื้อของหลายชิ้น</p></button> <button onclick="selectTopic('word-problem')" class="topic-btn p-4 rounded-2xl text-left transition-all hover:scale-105 shadow-md" style="background: #ffffff;"> <span class="text-3xl mb-2 block">📝</span> <span class="font-semibold" style="color: #92400e;">โจทย์ปัญหา</span> <p class="text-sm mt-1" style="color: #a16207;">แก้โจทย์ปัญหาในชีวิตจริง</p></button>
     </div>
    </div><!-- Question Area (Hidden initially) -->
    <div id="question-area" class="hidden">
     <div class="card-gradient rounded-3xl p-6 shadow-xl mb-4 animate-slide-in">
      <div id="question-content" class="text-center"><!-- Question will be displayed here -->
      </div><!-- Money Display -->
      <div id="money-display" class="flex flex-wrap justify-center gap-2 my-4"><!-- Visual money representation -->
      </div><!-- Answer Input -->
      <div class="mt-6"><label class="block text-center mb-2 font-medium" style="color: #92400e;">💡 คำตอบของคุณ (บาท)</label>
       <div class="flex justify-center gap-2"><input type="number" id="answer-input" class="w-40 px-4 py-3 text-2xl text-center rounded-xl border-2 focus:outline-none focus:ring-4" style="border-color: #fbbf24; background: #ffffff; color: #92400e;" placeholder="?" onkeypress="if(event.key === 'Enter') checkAnswer()"> <button onclick="checkAnswer()" class="px-6 py-3 rounded-xl font-semibold text-white transition-all hover:scale-105 shadow-lg" style="background: linear-gradient(135deg, #22c55e 0%, #16a34a 100%);"> ตรวจ ✓ </button>
       </div>
      </div>
     </div><!-- Feedback Area -->
     <div id="feedback-area" class="hidden rounded-3xl p-6 shadow-xl mb-4 animate-slide-in">
      <p id="feedback-text" class="text-xl font-semibold text-center"></p>
      <p id="feedback-detail" class="text-center mt-2"></p>
     </div><!-- Navigation Buttons -->
     <div class="flex justify-center gap-4"><button onclick="showTopicSelection()" class="px-6 py-3 rounded-xl font-semibold transition-all hover:scale-105 shadow-md" style="background: #ffffff; color: #92400e;"> ◀ เปลี่ยนหัวข้อ </button> <button id="next-btn" onclick="nextQuestion()" class="hidden px-6 py-3 rounded-xl font-semibold text-white transition-all hover:scale-105 shadow-lg" style="background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);"> ข้อถัดไป ▶ </button>
     </div>
    </div><!-- Creator Info -->
    <div class="mt-8 rounded-3xl p-4 shadow-lg text-center" style="background: rgba(255, 255, 255, 0.9);">
     <p class="text-sm mb-1" style="color: #92400e;">✨ ผู้สร้างเกม ✨</p>
     <p class="text-base font-semibold" style="color: #92400e;">เด็กหญิงญาดาวสุ โชติขุนทด</p>
     <p class="text-sm" style="color: #a16207;">ชั้นประถมศึกษาปีที่ 5 สาย MEP</p>
    </div><!-- Money Reference -->
    <div class="mt-6 rounded-3xl p-6 shadow-xl" style="background: #ffffff;">
     <h3 class="text-lg font-semibold mb-4 text-center" style="color: #92400e;">📚 ธนบัตรและเหรียญไทย</h3>
     <div class="flex flex-wrap justify-center gap-3">
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">25 สต.</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">50 สต.</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">1 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">2 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">5 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fef3c7;"><span class="text-2xl">🪙</span> <span class="text-sm font-medium" style="color: #92400e;">10 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #dcfce7;"><span class="text-2xl">💵</span> <span class="text-sm font-medium" style="color: #15803d;">20 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #dbeafe;"><span class="text-2xl">💵</span> <span class="text-sm font-medium" style="color: #1d4ed8;">50 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fee2e2;"><span class="text-2xl">💵</span> <span class="text-sm font-medium" style="color: #dc2626;">100 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #f3e8ff;"><span class="text-2xl">💵</span> <span class="text-sm font-medium" style="color: #7c3aed;">500 บาท</span>
      </div>
      <div class="flex flex-col items-center p-2 rounded-xl" style="background: #fce7f3;"><span class="text-2xl">💵</span> <span class="text-sm font-medium" style="color: #be185d;">1000 บาท</span>
      </div>
     </div>
    </div>
   </main>
  </div>
  <script>
    // Default configuration
    const defaultConfig = {
      app_title: 'คณิตศาสตร์การเงิน ป.5',
      encouragement_text: 'สู้ๆ นะคะ! มาเรียนรู้เรื่องเงินกันเถอะ',
      background_color: '#fef9c3',
      primary_color: '#92400e',
      accent_color: '#22c55e',
      text_color: '#a16207',
      card_color: '#ffffff',
      font_family: 'Kanit',
      font_size: 16
    };

    let config = { ...defaultConfig };
    let currentTopic = null;
    let currentQuestion = null;
    let correctAnswer = null;
    let score = 0;
    let questionNumber = 1;

    // Items for word problems
    const items = [
      { name: 'ดินสอ', emoji: '✏️', price: 5 },
      { name: 'ยางลบ', emoji: '🧽', price: 3 },
      { name: 'ไม้บรรทัด', emoji: '📏', price: 10 },
      { name: 'สมุด', emoji: '📓', price: 15 },
      { name: 'ปากกา', emoji: '🖊️', price: 12 },
      { name: 'กาว', emoji: '🧴', price: 8 },
      { name: 'กรรไกร', emoji: '✂️', price: 25 },
      { name: 'นม', emoji: '🥛', price: 15 },
      { name: 'ขนมปัง', emoji: '🍞', price: 20 },
      { name: 'น้ำผลไม้', emoji: '🧃', price: 10 },
      { name: 'ไอศกรีม', emoji: '🍦', price: 20 },
      { name: 'ขนม', emoji: '🍪', price: 10 },
      { name: 'แซนด์วิช', emoji: '🥪', price: 35 },
      { name: 'กล้วย', emoji: '🍌', price: 5 },
      { name: 'แอปเปิ้ล', emoji: '🍎', price: 15 }
    ];

    // Question generators
    function generateAdditionQuestion() {
      const num1 = Math.floor(Math.random() * 500) + 10;
      const num2 = Math.floor(Math.random() * 500) + 10;
      correctAnswer = num1 + num2;
      
      return {
        html: `
          <p class="text-lg mb-2" style="color: ${config.text_color};">คุณมีเงิน</p>
          <p class="text-4xl font-bold mb-2" style="color: ${config.primary_color};">${num1} บาท</p>
          <p class="text-lg mb-2" style="color: ${config.text_color};">แม่ให้เงินเพิ่มอีก</p>
          <p class="text-4xl font-bold mb-2" style="color: ${config.primary_color};">${num2} บาท</p>
          <p class="text-lg" style="color: ${config.text_color};">ตอนนี้คุณมีเงินทั้งหมดเท่าไหร่?</p>
        `,
        money: [num1, num2],
        operation: '+'
      };
    }

    function generateSubtractionQuestion() {
      const paid = [20, 50, 100, 500, 1000][Math.floor(Math.random() * 5)];
      const price = Math.floor(Math.random() * (paid - 5)) + 5;
      correctAnswer = paid - price;
      
      return {
        html: `
          <p class="text-lg mb-2" style="color: ${config.text_color};">ซื้อของราคา</p>
          <p class="text-4xl font-bold mb-2" style="color: ${config.primary_color};">${price} บาท</p>
          <p class="text-lg mb-2" style="color: ${config.text_color};">จ่ายด้วยธนบัตร</p>
          <p class="text-4xl font-bold mb-2" style="color: ${config.primary_color};">${paid} บาท</p>
          <p class="text-lg" style="color: ${config.text_color};">จะได้รับเงินทอนเท่าไหร่?</p>
        `,
        money: [paid, price],
        operation: '-'
      };
    }

    function generateMultiplicationQuestion() {
      const item = items[Math.floor(Math.random() * items.length)];
      const quantity = Math.floor(Math.random() * 8) + 2;
      correctAnswer = item.price * quantity;
      
      return {
        html: `
          <p class="text-lg mb-2" style="color: ${config.text_color};">ซื้อ${item.name} ${item.emoji}</p>
          <p class="text-lg mb-2" style="color: ${config.text_color};">ราคาชิ้นละ <span class="font-bold" style="color: ${config.primary_color};">${item.price} บาท</span></p>
          <p class="text-lg mb-2" style="color: ${config.text_color};">จำนวน <span class="font-bold" style="color: ${config.primary_color};">${quantity} ชิ้น</span></p>
          <p class="text-lg" style="color: ${config.text_color};">ต้องจ่ายเงินทั้งหมดเท่าไหร่?</p>
        `,
        money: [item.price, quantity],
        operation: '×',
        items: Array(quantity).fill(item.emoji)
      };
    }

    function generateWordProblem() {
      const problemTypes = [
        // Type 1: รวมหลายรายการ
        () => {
          const item1 = items[Math.floor(Math.random() * items.length)];
          let item2 = items[Math.floor(Math.random() * items.length)];
          while (item2.name === item1.name) {
            item2 = items[Math.floor(Math.random() * items.length)];
          }
          correctAnswer = item1.price + item2.price;
          return {
            html: `
              <p class="text-lg mb-3" style="color: ${config.text_color};">ไปซื้อของที่ร้านค้า</p>
              <p class="text-lg mb-1" style="color: ${config.text_color};">${item1.emoji} ${item1.name} ราคา <span class="font-bold" style="color: ${config.primary_color};">${item1.price} บาท</span></p>
              <p class="text-lg mb-3" style="color: ${config.text_color};">${item2.emoji} ${item2.name} ราคา <span class="font-bold" style="color: ${config.primary_color};">${item2.price} บาท</span></p>
              <p class="text-lg" style="color: ${config.text_color};">ต้องจ่ายเงินทั้งหมดเท่าไหร่?</p>
            `,
            items: [item1.emoji, item2.emoji]
          };
        },
        // Type 2: ซื้อของและรับเงินทอน
        () => {
          const item = items[Math.floor(Math.random() * items.length)];
          const moneyGiven = [50, 100][Math.floor(Math.random() * 2)];
          while (moneyGiven <= item.price) {
            item.price = Math.floor(Math.random() * 40) + 5;
          }
          correctAnswer = moneyGiven - item.price;
          return {
            html: `
              <p class="text-lg mb-2" style="color: ${config.text_color};">คุณมีเงิน <span class="font-bold" style="color: ${config.primary_color};">${moneyGiven} บาท</span></p>
              <p class="text-lg mb-2" style="color: ${config.text_color};">ซื้อ${item.emoji} ${item.name} ราคา <span class="font-bold" style="color: ${config.primary_color};">${item.price} บาท</span></p>
              <p class="text-lg" style="color: ${config.text_color};">จะเหลือเงินเท่าไหร่?</p>
            `,
            items: [item.emoji, '💵']
          };
        },
        // Type 3: แบ่���เงิน
        () => {
          const people = Math.floor(Math.random() * 4) + 2;
          const total = people * (Math.floor(Math.random() * 20) + 10);
          correctAnswer = total / people;
          return {
            html: `
              <p class="text-lg mb-2" style="color: ${config.text_color};">คุณแม่มีเงิน <span class="font-bold" style="color: ${config.primary_color};">${total} บาท</span></p>
              <p class="text-lg mb-2" style="color: ${config.text_color};">แบ่งให้ลูกๆ <span class="font-bold" style="color: ${config.primary_color};">${people} คน</span> เท่าๆ กัน</p>
              <p class="text-lg" style="color: ${config.text_color};">แต่ละคนได้รับเงินคนละเท่าไหร่?</p>
            `,
            items: Array(people).fill('👧')
          };
        }
      ];
      
      return problemTypes[Math.floor(Math.random() * problemTypes.length)]();
    }

    function selectTopic(topic) {
      currentTopic = topic;
      document.getElementById('topic-selection').classList.add('hidden');
      document.getElementById('question-area').classList.remove('hidden');
      generateQuestion();
    }

    function showTopicSelection() {
      document.getElementById('topic-selection').classList.remove('hidden');
      document.getElementById('question-area').classList.add('hidden');
      document.getElementById('feedback-area').classList.add('hidden');
      document.getElementById('next-btn').classList.add('hidden');
    }

    function generateQuestion() {
      let question;
      
      switch(currentTopic) {
        case 'addition':
          question = generateAdditionQuestion();
          break;
        case 'subtraction':
          question = generateSubtractionQuestion();
          break;
        case 'multiplication':
          question = generateMultiplicationQuestion();
          break;
        case 'word-problem':
          question = generateWordProblem();
          break;
      }
      
      document.getElementById('question-content').innerHTML = question.html;
      
      // Display items/money visualization
      const moneyDisplay = document.getElementById('money-display');
      if (question.items) {
        moneyDisplay.innerHTML = question.items.map(emoji => 
          `<span class="text-3xl animate-bounce-coin" style="animation-delay: ${Math.random() * 0.5}s;">${emoji}</span>`
        ).join('');
      } else {
        moneyDisplay.innerHTML = '';
      }
      
      document.getElementById('answer-input').value = '';
      document.getElementById('answer-input').focus();
      document.getElementById('feedback-area').classList.add('hidden');
      document.getElementById('next-btn').classList.add('hidden');
    }

    function checkAnswer() {
      const userAnswer = parseFloat(document.getElementById('answer-input').value);
      const feedbackArea = document.getElementById('feedback-area');
      const feedbackText = document.getElementById('feedback-text');
      const feedbackDetail = document.getElementById('feedback-detail');
      
      if (isNaN(userAnswer)) {
        feedbackArea.className = 'error-gradient rounded-3xl p-6 shadow-xl mb-4 animate-slide-in';
        feedbackText.innerHTML = '❓ กรุณาใส่คำตอบด้วยค่ะ';
        feedbackText.style.color = '#dc2626';
        feedbackDetail.innerHTML = '';
        feedbackArea.classList.remove('hidden');
        return;
      }
      
      feedbackArea.classList.remove('hidden');
      
      if (userAnswer === correctAnswer) {
        score += 10;
        document.getElementById('score').textContent = score;
        feedbackArea.className = 'success-gradient rounded-3xl p-6 shadow-xl mb-4 animate-slide-in';
        feedbackText.innerHTML = '🎉 ถูกต้อง! เก่งมาก!';
        feedbackText.style.color = '#15803d';
        feedbackDetail.innerHTML = `<span class="text-2xl">⭐⭐⭐</span><br>คำตอบคือ <strong>${correctAnswer} บาท</strong>`;
        feedbackDetail.style.color = '#166534';
      } else {
        feedbackArea.className = 'error-gradient rounded-3xl p-6 shadow-xl mb-4 animate-slide-in';
        feedbackText.innerHTML = '😅 ลองใหม่นะ!';
        feedbackText.style.color = '#dc2626';
        feedbackDetail.innerHTML = `คำตอบที่ถูกต้องคือ <strong>${correctAnswer} บาท</strong>`;
        feedbackDetail.style.color = '#991b1b';
      }
      
      document.getElementById('next-btn').classList.remove('hidden');
    }

    function nextQuestion() {
      questionNumber++;
      document.getElementById('question-num').textContent = questionNumber;
      generateQuestion();
    }

    // Element SDK Integration
    async function onConfigChange(newConfig) {
      const title = newConfig.app_title || defaultConfig.app_title;
      const encouragement = newConfig.encouragement_text || defaultConfig.encouragement_text;
      const bgColor = newConfig.background_color || defaultConfig.background_color;
      const primaryColor = newConfig.primary_color || defaultConfig.primary_color;
      const textColor = newConfig.text_color || defaultConfig.text_color;
      const fontFamily = newConfig.font_family || defaultConfig.font_family;
      const fontSize = newConfig.font_size || defaultConfig.font_size;
      
      document.getElementById('main-title').textContent = title;
      document.getElementById('main-title').style.color = primaryColor;
      document.getElementById('encouragement').textContent = encouragement;
      document.getElementById('encouragement').style.color = textColor;
      
      document.body.style.fontFamily = `${fontFamily}, Kanit, sans-serif`;
      document.body.style.fontSize = `${fontSize}px`;
    }

    function mapToCapabilities(cfg) {
      return {
        recolorables: [
          {
            get: () => cfg.background_color || defaultConfig.background_color,
            set: (value) => {
              cfg.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          {
            get: () => cfg.card_color || defaultConfig.card_color,
            set: (value) => {
              cfg.card_color = value;
              window.elementSdk.setConfig({ card_color: value });
            }
          },
          {
            get: () => cfg.primary_color || defaultConfig.primary_color,
            set: (value) => {
              cfg.primary_color = value;
              window.elementSdk.setConfig({ primary_color: value });
            }
          },
          {
            get: () => cfg.accent_color || defaultConfig.accent_color,
            set: (value) => {
              cfg.accent_color = value;
              window.elementSdk.setConfig({ accent_color: value });
            }
          },
          {
            get: () => cfg.text_color || defaultConfig.text_color,
            set: (value) => {
              cfg.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => cfg.font_family || defaultConfig.font_family,
          set: (value) => {
            cfg.font_family = value;
            window.elementSdk.setConfig({ font_family: value });
          }
        },
        fontSizeable: {
          get: () => cfg.font_size || defaultConfig.font_size,
          set: (value) => {
            cfg.font_size = value;
            window.elementSdk.setConfig({ font_size: value });
          }
        }
      };
    }

    function mapToEditPanelValues(cfg) {
      return new Map([
        ['app_title', cfg.app_title || defaultConfig.app_title],
        ['encouragement_text', cfg.encouragement_text || defaultConfig.encouragement_text]
      ]);
    }

    // Initialize SDK
    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
      config = window.elementSdk.config || { ...defaultConfig };
      onConfigChange(config);
    }
  </script>
 <script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'9c032095f5f04f51',t:'MTc2ODc5MjEwMy4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
