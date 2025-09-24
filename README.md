<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CineScope - Discover Amazing Films</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap');
        body { font-family: 'Inter', sans-serif; }
        .star-rating { display: flex; gap: 2px; }
        .star { cursor: pointer; transition: all 0.2s; }
        .star:hover, .star.active { color: #fbbf24; }
        .movie-card { transition: all 0.3s ease; }
        .movie-card:hover { transform: translateY(-4px); }
        .gradient-bg { background: linear-gradient(135deg, #667eea 0%, #764ba2 100%); }
        .tab-btn { background: none; border: none; color: white; padding: 8px 0; border-bottom: 2px solid transparent; }
        .tab-btn.active { border-bottom-color: #fbbf24; }
    </style>
</head>
<body class="bg-gray-50">
    <!-- Header -->
    <header class="gradient-bg text-white shadow-lg">
        <div class="container mx-auto px-6 py-4">
            <div class="flex items-center justify-between">
                <div class="flex items-center space-x-3">
                    <div class="text-3xl">🎬</div>
                    <h1 class="text-2xl font-bold">CineScope</h1>
                </div>
                <nav class="hidden md:flex space-x-6">
                    <button onclick="switchTab('discover')" id="discoverTab" class="tab-btn hover:text-yellow-300 transition-colors border-b-2 border-yellow-300">Discover</button>
                    <button onclick="switchTab('toprated')" id="topratedTab" class="tab-btn hover:text-yellow-300 transition-colors">Top Rated</button>
                    <button onclick="switchTab('newreleases')" id="newreleasesTab" class="tab-btn hover:text-yellow-300 transition-colors">New Releases</button>
                    <button onclick="switchTab('myreviews')" id="myreviewsTab" class="tab-btn hover:text-yellow-300 transition-colors">My Reviews</button>
                </nav>
            </div>
        </div>
    </header>

    <!-- Search Section -->
    <section class="bg-white shadow-sm border-b">
        <div class="container mx-auto px-6 py-6">
            <div class="max-w-2xl mx-auto">
                <div class="relative">
                    <input type="text" id="searchInput" placeholder="Search for movies, actors, directors..." 
                           class="w-full px-4 py-3 pl-12 border border-gray-300 rounded-lg focus:ring-2 focus:ring-purple-500 focus:border-transparent">
                    <div class="absolute left-4 top-3.5 text-gray-400">🔍</div>
                </div>
            </div>
        </div>
    </section>

    <!-- Featured Movie -->
    <section class="bg-gradient-to-r from-gray-900 to-gray-800 text-white py-16">
        <div class="container mx-auto px-6">
            <div class="max-w-4xl mx-auto text-center">
                <h2 class="text-4xl font-bold mb-4">Featured This Week</h2>
                <div class="bg-black bg-opacity-30 rounded-xl p-8 backdrop-blur-sm">
                    <h3 class="text-3xl font-bold mb-2">The Shawshank Redemption</h3>
                    <p class="text-xl text-gray-300 mb-4">Drama • 1994 • 2h 22m</p>
                    <div class="flex justify-center items-center space-x-4 mb-6">
                        <div class="flex items-center space-x-2">
                            <span class="text-yellow-400 text-xl">⭐</span>
                            <span class="text-2xl font-bold">9.3</span>
                            <span class="text-gray-300">/10</span>
                        </div>
                        <div class="text-gray-300">•</div>
                        <div class="text-gray-300">2.3M reviews</div>
                    </div>
                    <p class="text-lg text-gray-200 mb-6 max-w-2xl mx-auto">
                        Two imprisoned men bond over a number of years, finding solace and eventual redemption through acts of common decency.
                    </p>
                    <button class="bg-purple-600 hover:bg-purple-700 px-8 py-3 rounded-lg font-semibold transition-colors">
                        Watch Trailer
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- Movies Grid -->
    <section class="py-12">
        <div class="container mx-auto px-6">
            <h2 class="text-3xl font-bold text-gray-800 mb-8">Popular Movies</h2>
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-6" id="moviesGrid">
                <!-- Movies will be populated by JavaScript -->
            </div>
        </div>
    </section>

    <!-- Movie Detail Modal -->
    <div id="movieModal" class="fixed inset-0 bg-black bg-opacity-50 hidden z-50 flex items-center justify-center p-4">
        <div class="bg-white rounded-xl max-w-2xl w-full max-h-[90vh] overflow-y-auto">
            <div class="p-6">
                <div class="flex justify-between items-start mb-4">
                    <h3 id="modalTitle" class="text-2xl font-bold text-gray-800"></h3>
                    <button onclick="closeModal()" class="text-gray-500 hover:text-gray-700 text-2xl">&times;</button>
                </div>
                
                <div class="mb-6">
                    <div class="flex items-center space-x-4 mb-4">
                        <div class="flex items-center space-x-2">
                            <span class="text-yellow-400 text-xl">⭐</span>
                            <span id="modalRating" class="text-xl font-bold"></span>
                            <span class="text-gray-500">/10</span>
                        </div>
                        <div id="modalGenre" class="text-gray-600"></div>
                        <div id="modalYear" class="text-gray-600"></div>
                    </div>
                    <p id="modalDescription" class="text-gray-700 mb-6"></p>
                </div>

                <!-- Rate This Movie -->
                <div class="mb-6 p-4 bg-gray-50 rounded-lg">
                    <h4 class="font-semibold mb-3">Rate this movie:</h4>
                    <div class="star-rating mb-4" id="userRating">
                        <span class="star text-2xl text-gray-300" data-rating="1">⭐</span>
                        <span class="star text-2xl text-gray-300" data-rating="2">⭐</span>
                        <span class="star text-2xl text-gray-300" data-rating="3">⭐</span>
                        <span class="star text-2xl text-gray-300" data-rating="4">⭐</span>
                        <span class="star text-2xl text-gray-300" data-rating="5">⭐</span>
                    </div>
                    <textarea id="reviewText" placeholder="Write your review..." 
                              class="w-full p-3 border border-gray-300 rounded-lg resize-none h-24 mb-3"></textarea>
                    <button onclick="submitReview()" class="bg-purple-600 hover:bg-purple-700 text-white px-6 py-2 rounded-lg font-semibold transition-colors">
                        Submit Review
                    </button>
                </div>

                <!-- Reviews Section -->
                <div>
                    <h4 class="font-semibold mb-4">Recent Reviews</h4>
                    <div id="reviewsList" class="space-y-4">
                        <!-- Reviews will be populated here -->
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // Sample movie data
        const allMovies = [
            {
                id: 1,
                title: "Inception",
                genre: "Sci-Fi",
                year: 2010,
                rating: 8.8,
                category: "discover",
                poster: "https://images.unsplash.com/photo-1489599735734-79b4169c2a78?w=400&h=600&fit=crop",
                description: "A thief who steals corporate secrets through dream-sharing technology is given the inverse task of planting an idea into the mind of a C.E.O.",
                reviews: [
                    { user: "MovieBuff92", rating: 9, text: "Mind-bending masterpiece! Nolan at his finest." },
                    { user: "CinemaLover", rating: 8, text: "Complex but rewarding. Great visuals and concept." }
                ]
            },
            {
                id: 2,
                title: "The Dark Knight",
                genre: "Action",
                year: 2008,
                rating: 9.0,
                category: "toprated",
                poster: "https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=400&h=600&fit=crop",
                description: "When the menace known as the Joker wreaks havoc and chaos on the people of Gotham, Batman must accept one of the greatest psychological and physical tests.",
                reviews: [
                    { user: "SuperheroFan", rating: 10, text: "Heath Ledger's Joker is unforgettable. Perfect superhero film." },
                    { user: "FilmCritic", rating: 9, text: "Dark, gritty, and absolutely brilliant storytelling." }
                ]
            },
            {
                id: 3,
                title: "Pulp Fiction",
                genre: "Crime",
                year: 1994,
                rating: 8.9,
                category: "toprated",
                poster: "https://images.unsplash.com/photo-1440404653325-ab127d49abc1?w=400&h=600&fit=crop",
                description: "The lives of two mob hitmen, a boxer, a gangster and his wife intertwine in four tales of violence and redemption.",
                reviews: [
                    { user: "TarantinoFan", rating: 10, text: "Iconic dialogue and non-linear storytelling at its best." },
                    { user: "VintageMovies", rating: 9, text: "Timeless classic that redefined cinema." }
                ]
            },
            {
                id: 4,
                title: "Forrest Gump",
                genre: "Drama",
                year: 1994,
                rating: 8.8,
                category: "discover",
                poster: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&h=600&fit=crop",
                description: "The presidencies of Kennedy and Johnson, the Vietnam War, and other historical events unfold from the perspective of an Alabama man.",
                reviews: [
                    { user: "HeartWarming", rating: 9, text: "Tom Hanks delivers an incredible performance. So touching!" },
                    { user: "ClassicFilms", rating: 8, text: "Beautiful story about life, love, and destiny." }
                ]
            },
            {
                id: 5,
                title: "The Matrix",
                genre: "Sci-Fi",
                year: 1999,
                rating: 8.7,
                category: "discover",
                poster: "https://images.unsplash.com/photo-1518709268805-4e9042af2176?w=400&h=600&fit=crop",
                description: "A computer programmer is led to fight an underground war against powerful computers who have constructed his entire reality with a system called the Matrix.",
                reviews: [
                    { user: "SciFiGeek", rating: 9, text: "Revolutionary special effects and philosophical depth." },
                    { user: "ActionFan", rating: 8, text: "Changed action movies forever. Incredible fight scenes." }
                ]
            },
            {
                id: 6,
                title: "Goodfellas",
                genre: "Crime",
                year: 1990,
                rating: 8.7,
                category: "toprated",
                poster: "https://images.unsplash.com/photo-1489599735734-79b4169c2a78?w=400&h=600&fit=crop",
                description: "The story of Henry Hill and his life in the mob, covering his relationship with his wife Karen Hill and his mob partners.",
                reviews: [
                    { user: "MobMovies", rating: 9, text: "Scorsese's masterpiece. Raw and authentic portrayal." },
                    { user: "CrimeDrama", rating: 8, text: "Brilliant performances and storytelling throughout." }
                ]
            },
            {
                id: 7,
                title: "Dune: Part Two",
                genre: "Sci-Fi",
                year: 2024,
                rating: 8.5,
                category: "newreleases",
                poster: "https://images.unsplash.com/photo-1446776653964-20c1d3a81b06?w=400&h=600&fit=crop",
                description: "Paul Atreides unites with Chani and the Fremen while seeking revenge against the conspirators who destroyed his family.",
                reviews: [
                    { user: "SciFiFan2024", rating: 9, text: "Visually stunning sequel that exceeds expectations!" },
                    { user: "EpicMovies", rating: 8, text: "Denis Villeneuve delivers another masterpiece." }
                ]
            },
            {
                id: 8,
                title: "Oppenheimer",
                genre: "Biography",
                year: 2023,
                rating: 8.4,
                category: "newreleases",
                poster: "https://images.unsplash.com/photo-1507003211169-0a1dd7228f2d?w=400&h=600&fit=crop",
                description: "The story of American scientist J. Robert Oppenheimer and his role in the development of the atomic bomb.",
                reviews: [
                    { user: "HistoryBuff", rating: 9, text: "Nolan's biographical masterpiece. Cillian Murphy is phenomenal." },
                    { user: "DramaLover", rating: 8, text: "Intense and thought-provoking historical drama." }
                ]
            },
            {
                id: 9,
                title: "Spider-Man: Across the Spider-Verse",
                genre: "Animation",
                year: 2023,
                rating: 8.7,
                category: "newreleases",
                poster: "https://images.unsplash.com/photo-1578662996442-48f60103fc96?w=400&h=600&fit=crop",
                description: "Miles Morales catapults across the Multiverse, where he encounters a team of Spider-People charged with protecting its very existence.",
                reviews: [
                    { user: "AnimationFan", rating: 10, text: "Revolutionary animation and storytelling. A visual feast!" },
                    { user: "ComicBookGuy", rating: 9, text: "Best Spider-Man movie ever made. Incredible multiverse story." }
                ]
            },
            {
                id: 10,
                title: "Everything Everywhere All at Once",
                genre: "Comedy",
                year: 2022,
                rating: 7.8,
                category: "newreleases",
                poster: "https://images.unsplash.com/photo-1440404653325-ab127d49abc1?w=400&h=600&fit=crop",
                description: "A middle-aged Chinese immigrant is swept up into an insane adventure in which she alone can save existence.",
                reviews: [
                    { user: "IndieFilmLover", rating: 8, text: "Chaotic brilliance! Michelle Yeoh is incredible." },
                    { user: "WeirdMovies", rating: 7, text: "Absolutely bonkers in the best way possible." }
                ]
            }
        ];

        let currentTab = 'discover';
        let movies = allMovies.filter(movie => movie.category === currentTab);
        let userReviews = [];

        let currentUserRating = 0;
        let currentMovieId = null;

        // Render movies grid
        function renderMovies(moviesToRender = movies) {
            const grid = document.getElementById('moviesGrid');
            grid.innerHTML = moviesToRender.map(movie => `
                <div class="movie-card bg-white rounded-xl shadow-lg overflow-hidden cursor-pointer" onclick="openMovieModal(${movie.id})">
                    <div class="h-64 bg-gradient-to-br from-purple-400 to-blue-500 flex items-center justify-center relative overflow-hidden">
                        ${movie.poster ? `<img src="${movie.poster}" alt="${movie.title}" class="w-full h-full object-cover" onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';">` : ''}
                        <div class="text-6xl ${movie.poster ? 'hidden' : 'flex'} items-center justify-center w-full h-full absolute inset-0">🎬</div>
                    </div>
                    <div class="p-4">
                        <h3 class="font-bold text-lg mb-2 text-gray-800">${movie.title}</h3>
                        <p class="text-gray-600 text-sm mb-2">${movie.genre} • ${movie.year}</p>
                        <div class="flex items-center justify-between">
                            <div class="flex items-center space-x-1">
                                <span class="text-yellow-400">⭐</span>
                                <span class="font-semibold">${movie.rating}</span>
                                <span class="text-gray-500 text-sm">/10</span>
                            </div>
                            <div class="text-gray-500 text-sm">${movie.reviews.length} reviews</div>
                        </div>
                    </div>
                </div>
            `).join('');
        }

        // Tab switching functionality
        function switchTab(tabName) {
            currentTab = tabName;
            
            // Update tab buttons
            document.querySelectorAll('.tab-btn').forEach(btn => {
                btn.classList.remove('active', 'border-b-2', 'border-yellow-300');
            });
            document.getElementById(tabName + 'Tab').classList.add('active', 'border-b-2', 'border-yellow-300');
            
            // Filter and render movies based on tab
            if (tabName === 'myreviews') {
                movies = allMovies.filter(movie => 
                    movie.reviews.some(review => review.user === 'You')
                );
            } else {
                movies = allMovies.filter(movie => movie.category === tabName);
            }
            
            renderMovies();
        }

        // Open movie modal
        function openMovieModal(movieId) {
            const movie = allMovies.find(m => m.id === movieId);
            currentMovieId = movieId;
            
            document.getElementById('modalTitle').textContent = movie.title;
            document.getElementById('modalRating').textContent = movie.rating;
            document.getElementById('modalGenre').textContent = movie.genre;
            document.getElementById('modalYear').textContent = movie.year;
            document.getElementById('modalDescription').textContent = movie.description;
            
            renderReviews(movie.reviews);
            resetUserRating();
            
            document.getElementById('movieModal').classList.remove('hidden');
        }

        // Close modal
        function closeModal() {
            document.getElementById('movieModal').classList.add('hidden');
            currentMovieId = null;
            currentUserRating = 0;
        }

        // Render reviews
        function renderReviews(reviews) {
            const reviewsList = document.getElementById('reviewsList');
            reviewsList.innerHTML = reviews.map(review => `
                <div class="border-l-4 border-purple-500 pl-4 py-2">
                    <div class="flex items-center space-x-2 mb-1">
                        <span class="font-semibold text-gray-800">${review.user}</span>
                        <div class="flex items-center space-x-1">
                            <span class="text-yellow-400 text-sm">⭐</span>
                            <span class="text-sm font-semibold">${review.rating}/10</span>
                        </div>
                    </div>
                    <p class="text-gray-700">${review.text}</p>
                </div>
            `).join('');
        }

        // Star rating functionality
        document.addEventListener('DOMContentLoaded', function() {
            const stars = document.querySelectorAll('.star');
            
            stars.forEach(star => {
                star.addEventListener('click', function() {
                    currentUserRating = parseInt(this.dataset.rating);
                    updateStarDisplay();
                });
                
                star.addEventListener('mouseenter', function() {
                    const rating = parseInt(this.dataset.rating);
                    highlightStars(rating);
                });
            });
            
            document.getElementById('userRating').addEventListener('mouseleave', function() {
                updateStarDisplay();
            });
        });

        function highlightStars(rating) {
            const stars = document.querySelectorAll('.star');
            stars.forEach((star, index) => {
                if (index < rating) {
                    star.classList.add('active');
                } else {
                    star.classList.remove('active');
                }
            });
        }

        function updateStarDisplay() {
            highlightStars(currentUserRating);
        }

        function resetUserRating() {
            currentUserRating = 0;
            updateStarDisplay();
            document.getElementById('reviewText').value = '';
        }

        // Submit review
        function submitReview() {
            const reviewText = document.getElementById('reviewText').value.trim();
            
            if (currentUserRating === 0) {
                alert('Please select a rating!');
                return;
            }
            
            if (!reviewText) {
                alert('Please write a review!');
                return;
            }
            
            const movie = allMovies.find(m => m.id === currentMovieId);
            const newReview = {
                user: 'You',
                rating: currentUserRating,
                text: reviewText
            };
            
            movie.reviews.unshift(newReview);
            userReviews.push({movieId: currentMovieId, review: newReview});
            
            // Update movie rating (simple average)
            const totalRating = movie.reviews.reduce((sum, review) => sum + review.rating, 0);
            movie.rating = (totalRating / movie.reviews.length).toFixed(1);
            
            renderReviews(movie.reviews);
            
            // Re-render current tab to update rating
            if (currentTab === 'myreviews') {
                movies = allMovies.filter(movie => 
                    movie.reviews.some(review => review.user === 'You')
                );
            } else {
                movies = allMovies.filter(movie => movie.category === currentTab);
            }
            renderMovies();
            
            resetUserRating();
            alert('Review submitted successfully!');
        }

        // Search functionality
        document.getElementById('searchInput').addEventListener('input', function(e) {
            const searchTerm = e.target.value.toLowerCase();
            if (searchTerm === '') {
                // Reset to current tab's movies when search is cleared
                if (currentTab === 'myreviews') {
                    movies = allMovies.filter(movie => 
                        movie.reviews.some(review => review.user === 'You')
                    );
                } else {
                    movies = allMovies.filter(movie => movie.category === currentTab);
                }
                renderMovies();
            } else {
                // Search within current tab's movies
                const filteredMovies = movies.filter(movie => 
                    movie.title.toLowerCase().includes(searchTerm) ||
                    movie.genre.toLowerCase().includes(searchTerm)
                );
                renderMovies(filteredMovies);
            }
        });

        // Close modal when clicking outside
        document.getElementById('movieModal').addEventListener('click', function(e) {
            if (e.target === this) {
                closeModal();
            }
        });

        // Initialize the app
        renderMovies();
    </script>
<script>(function(){function c(){var b=a.contentDocument||a.contentWindow.document;if(b){var d=b.createElement('script');d.innerHTML="window.__CF$cv$params={r:'983f0793d50889f0',t:'MTc1ODY4MjgwNi4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);";b.getElementsByTagName('head')[0].appendChild(d)}}if(document.body){var a=document.createElement('iframe');a.height=1;a.width=1;a.style.position='absolute';a.style.top=0;a.style.left=0;a.style.border='none';a.style.visibility='hidden';document.body.appendChild(a);if('loading'!==document.readyState)c();else if(window.addEventListener)document.addEventListener('DOMContentLoaded',c);else{var e=document.onreadystatechange||function(){};document.onreadystatechange=function(b){e(b);'loading'!==document.readyState&&(document.onreadystatechange=e,c())}}}})();</script></body>
</html>
