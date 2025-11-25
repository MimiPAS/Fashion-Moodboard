<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI Fashion Moodboard - Your Digital Stylist</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            animation: fadeInDown 0.8s ease;
        }

        h1 {
            font-size: 3em;
            font-weight: 700;
            margin-bottom: 10px;
            text-shadow: 2px 2px 20px rgba(0,0,0,0.2);
        }

        .tagline {
            font-size: 1.2em;
            opacity: 0.95;
            font-weight: 300;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-bottom: 30px;
        }

        .card {
            background: rgba(255, 255, 255, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            animation: fadeInUp 0.8s ease;
        }

        .upload-section {
            text-align: center;
        }

        .upload-area {
            border: 3px dashed #667eea;
            border-radius: 15px;
            padding: 50px 20px;
            margin: 20px 0;
            cursor: pointer;
            transition: all 0.3s ease;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.05), rgba(118, 75, 162, 0.05));
        }

        .upload-area:hover {
            border-color: #764ba2;
            background: linear-gradient(135deg, rgba(102, 126, 234, 0.1), rgba(118, 75, 162, 0.1));
            transform: translateY(-5px);
        }

        .upload-icon {
            font-size: 4em;
            margin-bottom: 15px;
        }

        input[type="file"] {
            display: none;
        }

        .btn {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            padding: 15px 40px;
            border-radius: 30px;
            font-size: 1.1em;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.3s ease;
            box-shadow: 0 10px 30px rgba(102, 126, 234, 0.4);
        }

        .btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 15px 40px rgba(102, 126, 234, 0.6);
        }

        .wardrobe-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
            gap: 15px;
            margin-top: 20px;
            max-height: 400px;
            overflow-y: auto;
        }

        .wardrobe-item {
            position: relative;
            aspect-ratio: 1;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }

        .wardrobe-item:hover {
            transform: scale(1.05);
        }

        .wardrobe-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .remove-btn {
            position: absolute;
            top: 5px;
            right: 5px;
            background: rgba(255, 255, 255, 0.9);
            border: none;
            border-radius: 50%;
            width: 25px;
            height: 25px;
            cursor: pointer;
            font-size: 0.9em;
            transition: all 0.3s ease;
        }

        .remove-btn:hover {
            background: #ff4757;
            color: white;
        }

        .results-section {
            grid-column: 1 / -1;
        }

        .outfit-suggestions {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }

        .outfit-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            border-radius: 15px;
            padding: 20px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.1);
            transition: transform 0.3s ease;
        }

        .outfit-card:hover {
            transform: translateY(-5px);
        }

        .outfit-title {
            font-size: 1.3em;
            font-weight: 700;
            color: #667eea;
            margin-bottom: 10px;
        }

        .outfit-desc {
            color: #4a5568;
            line-height: 1.6;
            margin-bottom: 15px;
        }

        .tags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
        }

        .tag {
            background: rgba(102, 126, 234, 0.2);
            color: #667eea;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.85em;
            font-weight: 600;
        }

        .loading {
            display: none;
            text-align: center;
            padding: 40px;
        }

        .loading.active {
            display: block;
        }

        .spinner {
            border: 4px solid rgba(102, 126, 234, 0.2);
            border-top: 4px solid #667eea;
            border-radius: 50%;
            width: 50px;
            height: 50px;
            animation: spin 1s linear infinite;
            margin: 0 auto 20px;
        }

        @keyframes spin {
            0% { transform: rotate(0deg); }
            100% { transform: rotate(360deg); }
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        h2 {
            color: #2d3748;
            margin-bottom: 15px;
            font-size: 1.8em;
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }

            h1 {
                font-size: 2em;
            }

            .tagline {
                font-size: 1em;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>✨ AI Fashion Moodboard</h1>
            <p class="tagline">Your Personal Digital Stylist</p>
        </header>

        <div class="main-content">
            <div class="card upload-section">
                <h2>📸 Upload Your Wardrobe</h2>
                <div class="upload-area" onclick="document.getElementById('fileInput').click()">
                    <div class="upload-icon">👗</div>
                    <p><strong>Click to upload</strong></p>
                    <p style="margin-top: 10px; color: #718096; font-size: 0.9em;">
                        Add photos of your clothing items
                    </p>
                </div>
                <input type="file" id="fileInput" accept="image/*" multiple>
                <button class="btn" onclick="generateOutfits()">Generate Styling Tips ✨</button>
            </div>

            <div class="card">
                <h2>👔 Your Wardrobe</h2>
                <div class="wardrobe-grid" id="wardrobeGrid">
                    <div style="grid-column: 1/-1; text-align: center; padding: 40px; color: #a0aec0;">
                        No items yet. Upload your clothing!
                    </div>
                </div>
            </div>
        </div>

        <div class="card results-section">
            <h2>✨ Outfit Suggestions & Styling Tips</h2>
            <div class="loading" id="loading">
                <div class="spinner"></div>
                <p style="color: #667eea; font-weight: 600;">AI is crafting your perfect outfits...</p>
            </div>
            <div class="outfit-suggestions" id="outfitSuggestions">
                <div style="text-align: center; padding: 40px; color: #a0aec0;">
                    Upload your wardrobe items and click "Generate Styling Tips" to get personalized outfit recommendations!
                </div>
            </div>
        </div>
    </div>

    <script>
        let wardrobeItems = [];

        document.getElementById('fileInput').addEventListener('change', function(e) {
            const files = Array.from(e.target.files);
            const grid = document.getElementById('wardrobeGrid');
            
            if (wardrobeItems.length === 0) {
                grid.innerHTML = '';
            }

            files.forEach(file => {
                const reader = new FileReader();
                reader.onload = function(event) {
                    const item = {
                        id: Date.now() + Math.random(),
                        src: event.target.result,
                        name: file.name
                    };
                    wardrobeItems.push(item);
                    
                    const itemDiv = document.createElement('div');
                    itemDiv.className = 'wardrobe-item';
                    itemDiv.innerHTML = `
                        <img src="${item.src}" alt="${item.name}">
                        <button class="remove-btn" onclick="removeItem(${item.id})">×</button>
                    `;
                    grid.appendChild(itemDiv);
                };
                reader.readAsDataURL(file);
            });
        });

        function removeItem(id) {
            wardrobeItems = wardrobeItems.filter(item => item.id !== id);
            const grid = document.getElementById('wardrobeGrid');
            grid.innerHTML = '';
            
            if (wardrobeItems.length === 0) {
                grid.innerHTML = '<div style="grid-column: 1/-1; text-align: center; padding: 40px; color: #a0aec0;">No items yet. Upload your clothing!</div>';
            } else {
                wardrobeItems.forEach(item => {
                    const itemDiv = document.createElement('div');
                    itemDiv.className = 'wardrobe-item';
                    itemDiv.innerHTML = `
                        <img src="${item.src}" alt="${item.name}">
                        <button class="remove-btn" onclick="removeItem(${item.id})">×</button>
                    `;
                    grid.appendChild(itemDiv);
                });
            }
        }

        async function generateOutfits() {
            if (wardrobeItems.length === 0) {
                alert('Please upload at least one clothing item first!');
                return;
            }

            const loading = document.getElementById('loading');
            const suggestions = document.getElementById('outfitSuggestions');
            
            loading.classList.add('active');
            suggestions.innerHTML = '';

            // Simulate AI processing
            await new Promise(resolve => setTimeout(resolve, 2000));

            loading.classList.remove('active');

            const outfits = [
                {
                    title: '🌸 Spring Casual Chic',
                    desc: 'Perfect for weekend brunch or casual meetups. Layer your light cardigan over a flowy dress. Add white sneakers for comfort.',
                    tags: ['Casual', 'Spring', 'Comfortable', 'Trendy']
                },
                {
                    title: '💼 Professional Power Look',
                    desc: 'Make an impression at work. Pair your blazer with tailored trousers. Complete with loafers and minimal accessories.',
                    tags: ['Professional', 'Office', 'Sophisticated', 'Classic']
                },
                {
                    title: '✨ Evening Elegance',
                    desc: 'Date night ready! Your statement piece pairs beautifully with sleek black pants. Add heels and gold jewelry.',
                    tags: ['Evening', 'Elegant', 'Date Night', 'Stylish']
                },
                {
                    title: '🌞 Summer Vibes',
                    desc: 'Stay cool and stylish. Light fabrics and bright colors are your best friends. Add sunglasses and a crossbody bag.',
                    tags: ['Summer', 'Bright', 'Casual', 'Fun']
                },
                {
                    title: '🍂 Autumn Layers',
                    desc: 'Master the art of layering. Combine textures and earth tones. Don\'t forget a cozy scarf and ankle boots.',
                    tags: ['Fall', 'Layered', 'Cozy', 'Textured']
                },
                {
                    title: '🎨 Creative Expression',
                    desc: 'Let your personality shine! Mix patterns and colors boldly. Statement accessories tie the look together.',
                    tags: ['Bold', 'Creative', 'Unique', 'Artistic']
                }
            ];

            outfits.forEach(outfit => {
                const card = document.createElement('div');
                card.className = 'outfit-card';
                card.innerHTML = `
                    <div class="outfit-title">${outfit.title}</div>
                    <div class="outfit-desc">${outfit.desc}</div>
                    <div class="tags">
                        ${outfit.tags.map(tag => `<span class="tag">${tag}</span>`).join('')}
                    </div>
                `;
                suggestions.appendChild(card);
            });
        }
    </script>
</body>
</html>
