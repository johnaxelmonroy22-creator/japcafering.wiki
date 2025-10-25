<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JAPCAFERING | Joyful. Memorable. Catering.</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Load Font Awesome for Icons -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <style>
        /* Custom styles for elegance and visibility */
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@100..900&family=Playfair+Display:ital,wght@0,400..900;1,400..900&display=swap');
        
        body {
            font-family: 'Inter', sans-serif;
            background-color: #f7f7f7;
            color: #1a1a1a;
        }
        .playfair {
            font-family: 'Playfair Display', serif;
        }
        .section-bg-dark {
            background-color: #0b1c3c; /* Deep Navy Blue */
            color: #f7f7f7;
        }
        .gold-text {
            color: #d4af37; /* Gold accent */
        }
        .service-card {
            transition: transform 0.3s, box-shadow 0.3s;
        }
        .service-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0, 0, 0, 0.1);
        }

        /* Styles for the new Gemini features */
        #loadingSpinner {
            border: 4px solid rgba(0, 0, 0, 0.1);
            border-left-color: #d4af37; /* Gold */
            border-radius: 50%;
            width: 40px;
            height: 40px;
            animation: spin 1s linear infinite;
            margin: 20px auto;
        }

        @keyframes spin {
            to { transform: rotate(360deg); }
        }

        /* Modal styles (replaces alert()) */
        .modal-backdrop {
            transition: opacity 0.3s ease;
        }
        .modal-content {
            transition: transform 0.3s ease;
        }

        /* Styling for the AI-generated results */
        #inspirationResult h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem; /* 24px */
            font-weight: 600;
            color: #d4af37; /* Gold */
            margin-top: 1.25rem; /* 20px */
            margin-bottom: 0.75rem; /* 12px */
        }
        #inspirationResult h4 {
            font-family: 'Playfair Display', serif;
            font-size: 1.25rem; /* 20px */
            font-weight: 500;
            color: #0b1c3c; /* Navy Blue */
            margin-top: 1rem;
            margin-bottom: 0.5rem;
        }
        #inspirationResult ul {
            list-style-type: disc;
            margin-left: 1.5rem; /* 24px */
            margin-bottom: 1rem; /* 16px */
        }
        #inspirationResult li {
            margin-bottom: 0.5rem; /* 8px */
        }
        #inspirationResult p {
            margin-bottom: 1rem; /* 16px */
        }
    </style>
</head>
<body>

    <!-- Navigation Bar -->
    <nav class="bg-white shadow-lg sticky top-0 z-50">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-20">
                <div class="flex-shrink-0">
                    <span class="playfair text-2xl font-bold text-gray-800">JAPCAFERING</span>
                </div>
                <div class="hidden md:flex space-x-8">
                    <a href="#about" class="text-gray-600 hover:text-gold-text transition duration-300">Company Profile</a>
                    <a href="#services" class="text-gray-600 hover:text-gold-text transition duration-300">Services</a>
                    <a href="#clients" class="text-gray-600 hover:text-gold-text transition duration-300">Clients</a>
                    <a href="#contact" class="text-gray-600 hover:text-gold-text transition duration-300">Contact</a>
                </div>
                <a href="#contact" class="hidden md:block bg-[#0b1c3c] hover:bg-gold-text text-white playfair font-semibold py-2 px-4 rounded-full shadow-lg transition duration-300">
                    Book Your Event
                </a>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="relative overflow-hidden h-[70vh] md:h-[90vh]">
        <!-- Placeholder for the Image (High-quality image of the catered table) -->
        <img src="https://placehold.co/1920x1080/0b1c3c/d4af37?text=Elegant+Catering+Table+Setup" 
             onerror="this.src='https://placehold.co/1920x1080/0b1c3c/d4af37?text=Elegant+Catering+Table+Setup'"
             alt="Elegant catering event setup by JAPCAFERING" 
             class="absolute inset-0 w-full h-full object-cover">
        
        <div class="absolute inset-0 bg-black bg-opacity-40 flex items-center justify-center text-center">
            <div class="max-w-4xl p-6 rounded-xl">
                <!-- Company Name & Logo Placeholder -->
                <div class="flex justify-center mb-4">
                    <!-- In a real app, use an img tag pointing to 'japfaering.jpg' here -->
                    <div class="bg-white/90 p-3 rounded-full shadow-2xl">
                        <i class="fas fa-utensils text-5xl gold-text"></i>
                    </div>
                </div>
                
                <h1 class="playfair text-5xl sm:text-7xl font-extrabold text-white leading-tight">
                    JAPCAFERING
                </h1>
                <p class="text-xl sm:text-2xl text-gold-text font-light mt-3 mb-6">
                    Joyful. Memorable. Catering.
                </p>
                <p class="text-white text-lg max-w-2xl mx-auto">
                    **Voted One of the Best Event Planners in the Philippines, Two Years Running!** We don't just plan events—we create meaningful, cherished experiences.
                </p>
            </div>
        </div>
    </header>

    <!-- Company Profile Section -->
    <section id="about" class="py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
            <h2 class="playfair text-4xl font-bold text-gray-800 border-b-2 border-gold-text inline-block pb-1">Company Profile</h2>
            <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">Founded in September 2023, JAPCAFERING is a leading partnership dedicated to excellence in event management and high-quality catering.</p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-12">
            
            <!-- Mission & Vision -->
            <div class="bg-white p-8 rounded-xl shadow-xl">
                <h3 class="playfair text-3xl font-semibold gold-text mb-4"><i class="fas fa-bullseye mr-2"></i> Our Mission</h3>
                <p class="text-gray-700 leading-relaxed">
                    Our mission is to create unforgettable moments that bring joy, love, and lasting memories to every celebration. We believe that every gathering is special, and through our passion, care, and dedication, we turn simple occasions into meaningful experiences that our clients and their loved ones will forever cherish.
                </p>
                
                <h3 class="playfair text-3xl font-semibold gold-text mt-8 mb-4"><i class="fas fa-gem mr-2"></i> Our Vision</h3>
                <p class="text-gray-700 leading-relaxed">
                    To be known as one of the best event planners in our country and to build stronger community relationships with our clients, becoming the most trusted name in the near future generations to come.
                </p>
            </div>

            <!-- Core Values & Awards -->
            <div class="section-bg-dark p-8 rounded-xl shadow-xl">
                <h3 class="playfair text-3xl font-semibold text-white mb-4"><i class="fas fa-handshake mr-2"></i> Core Values</h3>
                <ul class="space-y-4 text-gray-200">
                    <li><strong class="gold-text">TRUSTWORTHY:</strong> We assure honesty and integrity in every client relationship.</li>
                    <li><strong class="gold-text">EXCELLENCE:</strong> We uphold the best quality standard in every service we provide.</li>
                    <li><strong class="gold-text">COMPASSION:</strong> We offer the best care and concern to all our clients.</li>
                    <li><strong class="gold-text">INNOVATION:</strong> Uniquely focused on creating custom, themed experiences.</li>
                </ul>

                <h3 class="playfair text-3xl font-semibold text-white mt-8 mb-4"><i class="fas fa-trophy mr-2"></i> Awards & Achievements</h3>
                <p class="text-lg text-gold-text font-medium">
                    Back-to-Back Best Event Planner in the Philippines (2023 & 2024).
                </p>
            </div>
        </div>
    </section>
    
    <!-- Services Section -->
    <section id="services" class="py-16 md:py-24 bg-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="playfair text-4xl font-bold text-gray-800 border-b-2 border-gold-text inline-block pb-1">Our Services Offered</h2>
                <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">We offer a complete range of event planning and catering solutions for joyful, stress-free celebrations.</p>
            </div>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                
                <!-- Service 1: Full Event Planning -->
                <div class="service-card bg-white p-6 rounded-xl shadow-lg border-t-4 border-gold-text">
                    <i class="fas fa-calendar-check text-4xl gold-text mb-3"></i>
                    <h4 class="text-xl font-semibold text-gray-800 mb-2">Complete Event Planning</h4>
                    <p class="text-gray-600 text-sm">Full-service planning for all ages, from milestone birthdays to debuts, ensuring a seamless experience from start to finish.</p>
                </div>

                <!-- Service 2: Custom Decor -->
                <div class="service-card bg-white p-6 rounded-xl shadow-lg border-t-4 border-gold-text">
                    <i class="fas fa-palette text-4xl gold-text mb-3"></i>
                    <h4 class="text-xl font-semibold text-gray-800 mb-2">Custom & Themed Styling</h4>
                    <p class="text-gray-600 text-sm">Unique, custom, and Instagram-worthy decor to set the perfect ambiance for your event.</p>
                </div>

                <!-- Service 3: Catering & Cakes -->
                <div class="service-card bg-white p-6 rounded-xl shadow-lg border-t-4 border-gold-text">
                    <i class="fas fa-birthday-cake text-4xl gold-text mb-3"></i>
                    <h4 class="text-xl font-semibold text-gray-800 mb-2">Catering & Cake Services</h4>
                    <p class="text-gray-600 text-sm">High-quality food and custom-designed birthday cakes to complete your perfect celebration.</p>
                </div>

                <!-- Service 4: Entertainment -->
                <div class="service-card bg-white p-6 rounded-xl shadow-lg border-t-4 border-gold-text">
                    <i class="fas fa-theater-masks text-4xl gold-text mb-3"></i>
                    <h4 class="text-xl font-semibold text-gray-800 mb-2">Entertainment & Fun</h4>
                    <p class="text-gray-600 text-sm">We provide entertainment accommodations including clowns, magicians, photoshoots, and games.</p>
                </div>
            </div>
        </div>
    </section>
    
    <!-- Target Market & Clients Section -->
    <section id="clients" class="py-16 md:py-24 max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="text-center mb-12">
            <h2 class="playfair text-4xl font-bold text-gray-800 border-b-2 border-gold-text inline-block pb-1">Our Clients & Partnerships</h2>
            <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">We serve a wide range of clients from private celebrations to large corporate events.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-12">
            
            <!-- Target Market & Private Clients -->
            <div class="p-6 bg-white rounded-xl shadow-xl">
                <h3 class="playfair text-3xl font-semibold text-gray-800 mb-4"><i class="fas fa-users mr-2 gold-text"></i> Target Market</h3>
                <p class="text-gray-700 mb-6">Our services are ideal for anyone planning a significant event who values quality, detail, and a stress-free experience. We cater to:</p>
                <ul class="list-disc list-inside text-gray-700 space-y-2 ml-4">
                    <li class="font-semibold">Private Clients planning **Debut, Birthday, or Special Celebrations**.</li>
                    <li class="font-semibold">Corporate Clients requiring professional event management.</li>
                    <li class="font-semibold">Event Planners seeking reliable catering and entertainment partners.</li>
                </ul>
            </div>
            
            <!-- Corporate Clients & Partnerships -->
            <div class="p-6 section-bg-dark rounded-xl shadow-xl">
                <h3 class="playfair text-3xl font-semibold text-white mb-4"><i class="fas fa-briefcase mr-2 gold-text"></i> Key Clients & Partners</h3>
                <div class="mb-6">
                    <h4 class="text-xl font-semibold text-gold-text">Corporate & Institutional Clients:</h4>
                    <p class="text-gray-200 mt-1">Solaire, Selah Coprs, DLSU University</p>
                </div>
                <div>
                    <h4 class="text-xl font-semibold text-gold-text">Partnerships:</h4>
                    <p class="text-gray-200 mt-1">JAPCAFERING and Services, Local Music & Band, Event Hospitality Marketing Industry.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ✨ Gemini-Powered Event Inspiration Section -->
    <section id="inspiration" class="py-16 md:py-24 bg-gray-100">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="text-center mb-12">
                <h2 class="playfair text-4xl font-bold text-gray-800 border-b-2 border-gold-text inline-block pb-1">✨ Get Event Inspiration</h2>
                <p class="mt-4 text-lg text-gray-600 max-w-3xl mx-auto">Not sure where to start? Let our AI assistant help you brainstorm creative ideas for your next celebration!</p>
            </div>

            <div class="max-w-3xl mx-auto bg-white p-8 rounded-xl shadow-xl">
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 mb-6">
                    <div>
                        <label for="occasionType" class="block text-sm font-medium text-gray-700 mb-1">What's the occasion? *</label>
                        <input type="text" id="occasionType" placeholder="E.g., 18th Debut, Kids Birthday" class="w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-gold-text focus:border-gold-text">
                    </div>
                    <div>
                        <label for="eventTheme" class="block text-sm font-medium text-gray-700 mb-1">Any initial theme ideas?</label>
                        <input type="text" id="eventTheme" placeholder="E.g., Rustic, Marvel, Elegant Gala" class="w-full px-4 py-2 border border-gray-300 rounded-lg shadow-sm focus:ring-gold-text focus:border-gold-text">
                    </div>
                </div>

                <button id="generateButton" class="w-full bg-[#0b1c3c] hover:bg-gold-text text-white playfair font-semibold py-3 px-6 rounded-full shadow-lg transition duration-300 flex items-center justify-center space-x-2 disabled:opacity-50">
                    <i class="fas fa-magic"></i>
                    <span>✨ Generate Ideas</span>
                </button>

                <!-- Loading Spinner -->
                <div id="loadingSpinner" class="hidden w-10 h-10 mx-auto mt-8 border-4 border-t-transparent border-gold-text rounded-full animate-spin"></div>

                <!-- Inspiration Result -->
                <div id="inspirationResult" class="mt-8 text-gray-700 leading-relaxed">
                    <p class="text-center text-gray-500">Enter an occasion above and click 'Generate Ideas' to get started!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Call to Action / Footer -->
    <footer id="contact" class="section-bg-dark py-12 md:py-16">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 text-center">
            
            <h2 class="playfair text-4xl font-bold text-white mb-3">Ready to Plan Your Unforgettable Event?</h2>
            <p class="text-xl text-gray-300 mb-8">Contact JAPCAFERING today to discuss your vision and receive a personalized proposal.</p>
            
            <!-- Contact Information -->
            <div class="flex flex-col md:flex-row justify-center space-y-4 md:space-y-0 md:space-x-12 text-lg text-white">
                <div class="flex items-center justify-center">
                    <i class="fas fa-phone-alt text-gold-text mr-3"></i>
                    <a href="tel:02888JAPCAFE" class="hover:text-gold-text transition duration-300">(02) 888-JAPCAFE</a>
                </div>
                <div class="flex items-center justify-center">
                    <i class="fas fa-envelope text-gold-text mr-3"></i>
                    <a href="mailto:hello@japcafering.com" class="hover:text-gold-text transition duration-300">hello@japcafering.com</a>
                </div>
            </div>

            <div class="mt-8 text-gray-400">
                <i class="fas fa-map-marker-alt text-gold-text mr-2"></i>
                Holy Cross Bldg., Mahogany St. Brgy Bagumbayan, Taguig City
            </div>
            
            <p class="text-sm text-gray-500 mt-8">&copy; 2024 JAPCAFERING. All rights reserved.</p>
        </div>
    </footer>

    <!-- Modal for Errors -->
    <div id="errorModal" class="fixed inset-0 z-50 flex items-center justify-center p-4 modal-backdrop bg-black bg-opacity-50 opacity-0 pointer-events-none" aria-labelledby="modal-title" role="dialog" aria-modal="true">
        <div class="modal-content bg-white rounded-xl shadow-2xl w-full max-w-md p-6 transform scale-95 opacity-0">
            <div class="flex justify-between items-center mb-4">
                <h3 class="text-xl font-semibold playfair text-gray-800" id="modal-title">Heads Up!</h3>
                <button id="closeModalButton" class="text-gray-400 hover:text-gray-600">
                    <i class="fas fa-times text-2xl"></i>
                </button>
            </div>
            <p id="modalMessage" class="text-gray-600">This is a modal message.</p>
            <button id="modalOkButton" class="mt-6 w-full bg-[#0b1c3c] hover:bg-gold-text text-white playfair font-semibold py-2 px-4 rounded-full shadow-lg transition duration-300">
                OK
            </button>
        </div>
    </div>

    <!-- Gemini API Script -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            const generateButton = document.getElementById('generateButton');
            const occasionInput = document.getElementById('occasionType');
            const themeInput = document.getElementById('eventTheme');
            const loadingSpinner = document.getElementById('loadingSpinner');
            const inspirationResult = document.getElementById('inspirationResult');

            // Modal elements
            const errorModal = document.getElementById('errorModal');
            const modalContent = errorModal.querySelector('.modal-content');
            const modalMessage = document.getElementById('modalMessage');
            const closeModalButton = document.getElementById('closeModalButton');
            const modalOkButton = document.getElementById('modalOkButton');

            // --- Modal Logic ---
            const showModal = (message) => {
                modalMessage.textContent = message;
                errorModal.classList.remove('opacity-0', 'pointer-events-none');
                errorModal.classList.add('opacity-100', 'pointer-events-auto');
                modalContent.classList.remove('scale-95', 'opacity-0');
                modalContent.classList.add('scale-100', 'opacity-100');
            };

            const hideModal = () => {
                modalContent.classList.remove('scale-100', 'opacity-100');
                modalContent.classList.add('scale-95', 'opacity-0');
                setTimeout(() => {
                    errorModal.classList.remove('opacity-100', 'pointer-events-auto');
                    errorModal.classList.add('opacity-0', 'pointer-events-none');
                }, 300); // Wait for transition
            };

            closeModalButton.addEventListener('click', hideModal);
            modalOkButton.addEventListener('click', hideModal);
            errorModal.addEventListener('click', (e) => {
                if (e.target === errorModal) {
                    hideModal();
                }
            });

            // --- Gemini API Logic ---
            const apiKey = ""; // API key is handled by the environment
            const apiUrl = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;

            const systemPrompt = `You are an expert event planner for JAPCAFERING, a high-end catering and event company in the Philippines. Your brand is joyful, memorable, and innovative. A potential client is asking for ideas. Generate a creative, exciting, and well-structured list of suggestions. Format the response using HTML tags (e.g., "<h3>", "<h4>", "<p>", "<ul>", "<li>"). Do not use markdown. Start with a friendly, encouraging title like "<h3>Here's a Joyful Idea for You!</h3>". Focus on: 1. A Creative Theme Concept, 2. Decor Ideas, 3. Food & Catering Suggestions, 4. Entertainment/Activity Ideas. Use strong tags for emphasis inside paragraphs/list items.`;

            /**
             * Fetches a response from the Gemini API with exponential backoff.
             */
            async function fetchGemini(userPrompt, maxRetries = 5) {
                let delay = 1000;
                for (let i = 0; i < maxRetries; i++) {
                    try {
                        const payload = {
                            contents: [{ parts: [{ text: userPrompt }] }],
                            systemInstruction: {
                                parts: [{ text: systemPrompt }]
                            },
                        };

                        const response = await fetch(apiUrl, {
                            method: 'POST',
                            headers: { 'Content-Type': 'application/json' },
                            body: JSON.stringify(payload)
                        });

                        if (!response.ok) {
                            throw new Error(`HTTP error! status: ${response.status}`);
                        }

                        const result = await response.json();
                        const text = result.candidates?.[0]?.content?.parts?.[0]?.text;

                        if (text) {
                            return text;
                        } else {
                            throw new Error("No content received from API.");
                        }

                    } catch (error) {
                        console.error(`Attempt ${i + 1} failed:`, error);
                        if (i === maxRetries - 1) {
                            throw error; // Throw error after last retry
                        }
                        await new Promise(res => setTimeout(res, delay));
                        delay *= 2; // Exponential backoff
                    }
                }
                throw new Error("Failed to fetch from Gemini API after retries.");
            }

            // --- Button Click Handler ---
            generateButton.addEventListener('click', async () => {
                const occasion = occasionInput.value.trim();
                const theme = themeInput.value.trim();

                if (!occasion) {
                    showModal("Please describe the occasion (e.g., 'Birthday', 'Debut') to get creative ideas.");
                    return;
                }

                // Set loading state
                generateButton.disabled = true;
                loadingSpinner.style.display = 'block';
                inspirationResult.innerHTML = '';
                generateButton.querySelector('span').textContent = '✨ Generating...';

                const userQuery = `Event Occasion: ${occasion}\nInitial Theme Idea: ${theme || 'None, surprise me!'}`;

                try {
                    const htmlResponse = await fetchGemini(userQuery);
                    inspirationResult.innerHTML = htmlResponse;
                } catch (error) {
                    console.error("Failed to generate inspiration:", error);
                    showModal("Sorry, I couldn't generate ideas at this time due to an API error. Please try again later.");
                } finally {
                    // Reset loading state
                    generateButton.disabled = false;
                    loadingSpinner.style.display = 'none';
                    generateButton.querySelector('span').textContent = '✨ Generate Ideas';
                }
            });
        });
    </script>

</body>
</html>
