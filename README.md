# fashionsens
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FashionSense AI - Elevate Your Style</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Arial', sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 20px;
        }

        header {
            text-align: center;
            color: white;
            padding: 60px 0;
        }

        h1 {
            font-size: 3.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }

        .subtitle {
            font-size: 1.3em;
            opacity: 0.9;
            margin-bottom: 30px;
        }

        .cta-button {
            display: inline-block;
            background: #ff6b6b;
            color: white;
            padding: 15px 40px;
            text-decoration: none;
            border-radius: 50px;
            font-size: 1.2em;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(255,107,107,0.4);
        }

        .cta-button:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(255,107,107,0.6);
            background: #ff5252;
        }

        .section {
            background: white;
            margin: 40px 0;
            padding: 50px;
            border-radius: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
        }

        .quiz-container {
            max-width: 600px;
            margin: 0 auto;
        }

        .question {
            margin-bottom: 30px;
            padding: 20px;
            background: #f8f9fa;
            border-radius: 15px;
            border-left: 5px solid #667eea;
        }

        .question h3 {
            margin-bottom: 15px;
            color: #444;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 10px;
        }

        .option {
            padding: 15px;
            background: white;
            border: 2px solid #e9ecef;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .option:hover {
            border-color: #667eea;
            transform: translateX(5px);
        }

        .option.selected {
            background: #667eea;
            color: white;
            border-color: #667eea;
        }

        .progress {
            width: 100%;
            height: 8px;
            background: #e9ecef;
            border-radius: 4px;
            margin-bottom: 30px;
            overflow: hidden;
        }

        .progress-bar {
            height: 100%;
            background: linear-gradient(90deg, #ff6b6b, #4ecdc4);
            width: 0%;
            transition: width 0.5s ease;
        }

        .results {
            text-align: center;
            display: none;
        }

        .style-profile {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 40px;
            border-radius: 20px;
            margin-top: 30px;
        }

        .outfit-suggestions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .outfit-card {
            background: white;
            padding: 25px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .outfit-card:hover {
            transform: translateY(-5px);
        }

        .outfit-image {
            width: 100%;
            height: 200px;
            background: #f0f0f0;
            border-radius: 10px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #999;
            font-size: 0.9em;
        }

        .tips-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            margin-top: 40px;
        }

        .tip-card {
            background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);
            padding: 30px;
            border-radius: 20px;
            text-align: center;
        }

        .tip-icon {
            font-size: 3em;
            margin-bottom: 15px;
        }

        footer {
            text-align: center;
            color: white;
            padding: 40px 0;
            opacity: 0.9;
        }

        @media (max-width: 768px) {
            h1 { font-size: 2.5em; }
            .section { padding: 30px 20px; }
            .outfit-suggestions { grid-template-columns: 1fr; }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>🎨 FashionSense AI</h1>
            <p class="subtitle">Discover your perfect style in 60 seconds</p>
            <a href="#quiz" class="cta-button">Start Style Quiz</a>
        </header>

        <section class="section" id="quiz">
            <div class="quiz-container">
                <div class="progress">
                    <div class="progress-bar" id="progressBar"></div>
                </div>
                
                <div id="questions">
                    <!-- Questions will be populated by JavaScript -->
                </div>

                <div class="results" id="results">
                    <h2 id="profileTitle">Your Style Profile</h2>
                    <div class="style-profile" id="profileContent"></div>
                    <div class="outfit-suggestions" id="outfitSuggestions"></div>
                </div>

                <div style="text-align: center; margin-top: 30px;">
                    <button id="nextBtn" class="cta-button" onclick="nextQuestion()">Next Question</button>
                    <button id="restartBtn" class="cta-button" onclick="restartQuiz()" style="display: none; background: #4ecdc4;">New Style Quiz</button>
                </div>
            </div>
        </section>

        <section class="section">
            <h2 style="text-align: center; margin-bottom: 40px; color: #444;">Quick Fashion Tips</h2>
            <div class="tips-grid">
                <div class="tip-card">
                    <div class="tip-icon">👗</div>
                    <h3>Color Coordination</h3>
                    <p>Stick to 3 colors max per outfit. Neutrals + 1 accent color = perfect harmony.</p>
                </div>
                <div class="tip-card">
                    <div class="tip-icon">📏</div>
                    <h3>Fit is King</h3>
                    <p>Well-fitted clothes look expensive. Tailoring makes any outfit look designer.</p>
                </div>
                <div class="tip-card">
                    <div class="tip-icon">👞</div>
                    <h3>Shoe Game</h3>
                    <p>Clean, polished shoes elevate any look. Invest in quality over quantity.</p>
                </div>
                <div class="tip-card">
                    <div class="tip-icon">⏰</div>
                    <h3>Timeless Basics</h3>
                    <p>Build around white shirt, dark jeans, quality jacket. Style follows.</p>
                </div>
            </div>
        </section>
    </div>

    <footer>
        <p>Made with ❤️ for fashion lovers everywhere | FashionSense AI © 2024</p>
    </footer>

    <script>
        const quizData = [
            {
                question: "What's your daily vibe?",
                options: ["Casual & comfy", "Chic & polished", "Bold & edgy", "Classic & timeless"]
            },
            {
                question: "Preferred color palette?",
                options: ["Earth tones & neutrals", "Bright & vibrant", "Black, white, monochrome", "Pastels & soft colors"]
            },
            {
                question: "What's your body type goal?",
                options: ["Balanced proportions", "Slim & streamlined", "Athletic & structured", "Relaxed & flowy"]
            },
            {
                question: "Occasion focus?",
                options: ["Work & professional", "Weekend casual", "Social events", "All occasions"]
            },
            {
                question: "Accessory style?",
                options: ["Minimal & elegant", "Statement pieces", "Layered & mixed", "Classic watches/jewelry"]
            }
        ];

        let currentQuestion = 0;
        let answers = [];
        const styles = {
            0: "Casual Chic", 1: "Modern Classic", 2: "Street Edge", 3: "Soft Romantic"
        };

        function initQuiz() {
            loadQuestion();
            document.getElementById('nextBtn').style.display = 'block';
            document.getElementById('restartBtn').style.display = 'none';
        }

        function loadQuestion() {
            const questionsContainer = document.getElementById('questions');
            const question = quizData[currentQuestion];
            
            questionsContainer.innerHTML = `
                <div class="question">
                    <h3>${currentQuestion + 1}. ${question.question}</h3>
                    <div class="options">
                        ${question.options.map((option, index) => 
                            `<div class="option" onclick="selectOption(${index})">${option}</div>`
                        ).join('')}
                    </div>
                </div>
            `;

            updateProgress();
        }

        function selectOption(index) {
            const options = document.querySelectorAll('.option');
            options.forEach(opt => opt.classList.remove('selected'));
            options[index].classList.add('selected');
            answers[currentQuestion] = index;
        }

        function nextQuestion() {
            if (!answers[currentQuestion] && answers[currentQuestion] !== 0) {
                alert('Please select an option!');
                return;
            }

            if (currentQuestion < quizData.length - 1) {
                currentQuestion++;
                loadQuestion();
            } else {
                showResults();
            }
        }

        function updateProgress() {
            const progress = ((currentQuestion + 1) / quizData.length) * 100;
            document.getElementById('progressBar').style.width = progress + '%';
        }

        function showResults() {
            const dominantStyle = getDominantStyle();
            const profile = getStyleProfile(dominantStyle);
            
            document.getElementById('questions').style.display = 'none';
            document.getElementById('nextBtn').style.display = 'none';
            document.getElementById('results').style.display = 'block';
            document.getElementById('restartBtn').style.display = 'inline-block';
            
            document.getElementById('profileTitle').textContent = `Your Style: ${profile.name}`;
            document.getElementById('profileContent').innerHTML = `
                <p style="font-size: 1.3em; margin-bottom: 20px;">${profile.description}</p>
                <p><strong>Colors:</strong> ${profile.colors}</p>
                <p><strong>Key Pieces:</strong> ${profile.keyPieces}</p>
            `;
            
            document.getElementById('outfitSuggestions').innerHTML = `
                <div class="outfit-card">
                    <div class="outfit-image">👔 Work Ready</div>
                    <h4>${profile.outfits[0]}</h4>
                    <p>Perfect for office or meetings</p>
                </div>
                <div class="outfit-card">
                    <div class="outfit-image">👟 Weekend Vibes</div>
                    <h4>${profile.outfits[1]}</h4>
                    <p>Ideal for casual hangouts</p>
                </div>
                <div class="outfit-card">
                    <div class="outfit-image">🍸 Date Night</div>
                    <h4>${profile.outfits[2]}</h4>
                    <p>Turn heads effortlessly</p>
                </div>
            `;
        }

        function getDominantStyle() {
            const counts = [0, 0, 0, 0];
            answers.forEach(answer => counts[answer]++;
            return counts.indexOf(Math.max(...counts));
        }

        function getStyleProfile(styleIndex) {
            const profiles = [
                {
                    name: "Casual Chic ✨",
                    description: "Effortless style with premium basics. Comfort meets sophistication.",
                    colors: "Navy, cream, olive, rust",
                    keyPieces: "Cashmere sweaters, straight jeans, leather sneakers",
                    outfits: ["Blazer + jeans", "Sweater + chinos", "Shirt dress"]
                },
                {
                    name: "Modern Classic 🖤",
                    description: "Timeless elegance with contemporary cuts. Always appropriate.",
                    colors: "Black, white, camel, grey",
                    keyPieces: "Tailored blazer, white oxford, loafers",
                    outfits: ["Suit separates", "Trench + trousers", "Silk blouse look"]
                },
                {
                    name: "Street Edge 🔥",
                    description: "Bold patterns and textures. Make a statement without trying too hard.",
                    colors: "Burgundy, forest green, mustard, charcoal",
                    keyPieces: "Oversized jacket, cargo pants, combat boots",
                    outfits: ["Layered streetwear", "Monochrome edge", "Pattern mixing"]
                },
                {
                    name: "Soft Romantic 🌸",
                    description: "Feminine details with relaxed silhouettes. Effortlessly beautiful.",
                    colors: "Blush, lavender, sage, ivory",
                    keyPieces: "Flowy midi skirts, silk blouses, ballet flats",
                    outfits: ["Wrap dress", "Skirt + sweater", "Floral midi"]
                }
            ];
            return profiles[styleIndex];
        }

        function restartQuiz() {
            currentQuestion = 0;
            answers = [];
            document.getElementById('questions').style.display = 'block';
            document.getElementById('results').style.display = 'none';
            document.getElementById('nextBtn').style.display = 'block';
            document.getElementById('restartBtn').style.display = 'none';
            initQuiz();
        }

        // Initialize quiz when page loads
        window.onload = initQuiz;

        // Smooth scroll for CTA
        document.querySelector('.cta-button').addEventListener('click', function(e) {
            e.preventDefault();
            document.getElementById('quiz').scrollIntoView({ behavior: 'smooth' });
        });
    </script>
</body>
</html>
