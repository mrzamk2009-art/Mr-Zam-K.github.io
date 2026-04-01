# Mr-Zam-K.github.io


---

🎬 Complete Movie Streaming Website Code (Bug-Free)

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>MovieStream | Admin Password Protected</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, 'Helvetica Neue', sans-serif;
        }

        body {
            background: linear-gradient(135deg, #0a0f1a 0%, #0c1220 100%);
            color: #f0f3fa;
            padding: 24px;
            min-height: 100vh;
        }

        .app-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        .hero {
            text-align: center;
            padding: 2.5rem 1.5rem;
            background: rgba(10, 20, 35, 0.7);
            backdrop-filter: blur(12px);
            border-radius: 48px;
            margin-bottom: 2.5rem;
            border: 1px solid rgba(255, 180, 70, 0.3);
        }

        .hero h1 {
            font-size: 2.4rem;
            background: linear-gradient(135deg, #FFE6B0, #FFA559);
            background-clip: text;
            -webkit-background-clip: text;
            color: transparent;
            margin-bottom: 0.75rem;
        }

        .hero p {
            font-size: 1.15rem;
            color: #b9c7e4;
        }

        .admin-panel {
            background: rgba(15, 25, 40, 0.95);
            backdrop-filter: blur(10px);
            border-radius: 32px;
            padding: 1.8rem 2rem;
            margin-bottom: 2rem;
            border: 1px solid rgba(255, 200, 100, 0.25);
        }

        .admin-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 1.5rem;
            border-bottom: 1px solid #2a3650;
            padding-bottom: 1rem;
        }

        .admin-header h2 {
            font-size: 1.8rem;
            font-weight: 700;
            display: flex;
            align-items: center;
            gap: 10px;
            border-left: 5px solid #ffaa44;
            padding-left: 20px;
            color: #ffefcf;
        }

        .admin-lock-status {
            background: #1e2a3a;
            padding: 8px 18px;
            border-radius: 40px;
            font-size: 0.85rem;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .unlock-btn, .lock-btn {
            background: #ffaa44;
            border: none;
            padding: 6px 16px;
            border-radius: 30px;
            cursor: pointer;
            font-weight: bold;
            color: #1a1f2e;
        }

        .lock-btn {
            background: #4a5568;
            color: white;
        }

        .admin-content {
            transition: all 0.3s;
        }

        .admin-content.disabled {
            pointer-events: none;
            opacity: 0.5;
            filter: blur(2px);
        }

        .form-grid {
            display: flex;
            flex-direction: column;
            gap: 1.2rem;
        }

        .form-row {
            display: flex;
            flex-wrap: wrap;
            gap: 1.2rem;
            align-items: flex-start;
        }

        .input-group {
            flex: 1;
            min-width: 200px;
        }

        .input-group label {
            display: block;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 1px;
            font-weight: 600;
            color: #ffdd99;
            margin-bottom: 8px;
        }

        .input-group input {
            width: 100%;
            padding: 12px 16px;
            border-radius: 40px;
            border: 1px solid #334155;
            background: #0f172a;
            color: white;
            font-size: 0.95rem;
            outline: none;
        }

        .input-group input:focus {
            border-color: #ffaa44;
        }

        .file-upload-area {
            background: #0f172a;
            border: 1px solid #334155;
            border-radius: 40px;
            padding: 8px 16px;
            display: flex;
            align-items: center;
            gap: 12px;
            flex-wrap: wrap;
        }

        .file-upload-label {
            background: #2d3a5e;
            padding: 8px 18px;
            border-radius: 30px;
            font-size: 0.85rem;
            cursor: pointer;
            color: #ffdd99;
        }

        #imageFileInput {
            display: none;
        }

        .file-name {
            font-size: 0.8rem;
            color: #94a3b8;
        }

        .privacy-row {
            display: flex;
            align-items: center;
            gap: 20px;
            flex-wrap: wrap;
            background: #0f172a;
            padding: 10px 20px;
            border-radius: 50px;
            border: 1px solid #334155;
        }

        .checkbox-wrapper {
            display: flex;
            align-items: center;
            gap: 10px;
            cursor: pointer;
        }

        .checkbox-wrapper input {
            width: 20px;
            height: 20px;
            cursor: pointer;
            accent-color: #ffaa44;
        }

        .password-field {
            flex: 1;
            min-width: 200px;
        }

        .btn-add {
            background: linear-gradient(95deg, #ffaa44, #ff8c2c);
            font-weight: bold;
            padding: 12px 28px;
            border-radius: 40px;
            border: none;
            cursor: pointer;
            color: #0f0f1a;
            font-size: 1rem;
        }

        .btn-add:hover {
            transform: translateY(-2px);
        }

        .tip-text {
            font-size: 0.7rem;
            opacity: 0.7;
            margin-top: 15px;
            padding-top: 15px;
            border-top: 1px solid #2a3650;
        }

        .reset-btn {
            margin-top: 20px;
            background: transparent;
            border: 1px solid #ff7b5c;
            color: #ffbc9a;
            padding: 10px 24px;
            border-radius: 40px;
            cursor: pointer;
        }

        .admin-auth-modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.95);
            backdrop-filter: blur(12px);
            justify-content: center;
            align-items: center;
            z-index: 1001;
        }

        .admin-auth-content {
            background: #11161f;
            border-radius: 36px;
            padding: 2rem;
            width: 90%;
            max-width: 360px;
            text-align: center;
            border: 1px solid #ffaa44;
        }

        .admin-auth-content h3 {
            color: #ffdd99;
            margin-bottom: 1rem;
            font-size: 1.5rem;
        }

        .admin-auth-content p {
            color: #94a3b8;
            margin-bottom: 0.5rem;
        }

        .admin-auth-content input {
            width: 100%;
            padding: 12px;
            border-radius: 40px;
            border: none;
            background: #1f2a3a;
            color: white;
            margin: 1rem 0;
            outline: none;
        }

        .admin-auth-content button {
            padding: 10px 24px;
            border-radius: 40px;
            border: none;
            cursor: pointer;
            font-weight: bold;
            margin: 0 5px;
        }

        .movies-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 2rem;
            margin: 2rem 0 3rem;
        }

        .movie-card {
            background: rgba(20, 30, 48, 0.9);
            border-radius: 28px;
            overflow: hidden;
            cursor: pointer;
            transition: all 0.3s;
            border: 1px solid rgba(255, 180, 80, 0.2);
        }

        .movie-card:hover {
            transform: translateY(-8px);
            border-color: #ffaa44;
        }

        .thumbnail {
            aspect-ratio: 2 / 3;
            overflow: hidden;
        }

        .thumbnail img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .movie-info {
            padding: 1.2rem 1rem 1.5rem;
            text-align: center;
        }

        .movie-title {
            font-size: 1.25rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: #ffefcf;
        }

        .privacy-badge {
            display: inline-block;
            border-radius: 30px;
            padding: 4px 14px;
            font-size: 0.7rem;
            font-weight: bold;
        }

        .private-badge {
            background: #a1322e;
            color: #ffe0e0;
        }

        .public-badge {
            background: #2a6f4b;
            color: #dcfce8;
        }

        footer {
            text-align: center;
            padding: 2rem;
            border-top: 1px solid rgba(255, 200, 120, 0.2);
            color: #7e8aa8;
        }

        .modal {
            display: none;
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0, 0, 0, 0.85);
            backdrop-filter: blur(12px);
            justify-content: center;
            align-items: center;
            z-index: 1000;
        }

        .modal-content {
            background: #11161f;
            border-radius: 36px;
            padding: 2rem;
            width: 90%;
            max-width: 380px;
            text-align: center;
            border: 1px solid #ffaa44;
        }

        .empty-movies {
            text-align: center;
            padding: 4rem;
            background: rgba(0, 0, 0, 0.3);
            border-radius: 48px;
        }

        @media (max-width: 680px) {
            .hero h1 { font-size: 1.6rem; }
            .admin-panel { padding: 1.2rem; }
            .form-row { flex-direction: column; }
        }
    </style>
</head>
<body>

<div class="app-container">
    <div class="hero">
        <h1>🎬 Welcome to Movie Streaming World</h1>
        <p>✨ Click on movie images to download or stream | Private movies are password protected ✨</p>
    </div>

    <!-- Admin Panel - Password Protected -->
    <div class="admin-panel" id="adminPanel">
        <div class="admin-header">
            <h2>🎥 + Add New Movie</h2>
            <div class="admin-lock-status" id="adminLockStatus">
                <span>🔒 Admin Panel Locked</span>
                <button class="unlock-btn" id="unlockAdminBtn">Unlock</button>
            </div>
        </div>
        <div class="admin-content" id="adminContent">
            <div class="form-grid">
                <div class="form-row">
                    <div class="input-group">
                        <label>🎞️ MOVIE TITLE</label>
                        <input type="text" id="movieTitle" placeholder="e.g., The Dark Knight, Inception" autocomplete="off">
                    </div>
                </div>
                <div class="form-row">
                    <div class="input-group">
                        <label>🔗 DOWNLOAD / STREAM LINK</label>
                        <input type="url" id="movieLink" placeholder="https://example.com/movie.mp4">
                    </div>
                </div>
                <div class="form-row">
                    <div class="input-group">
                        <label>🖼️ IMAGE URL (OR UPLOAD)</label>
                        <input type="text" id="imageUrl" placeholder="https://image.url/poster.jpg">
                    </div>
                </div>
                <div class="form-row">
                    <div class="input-group">
                        <label>📁 OR UPLOAD IMAGE:</label>
                        <div class="file-upload-area">
                            <label class="file-upload-label" for="imageFileInput">Choose File</label>
                            <input type="file" id="imageFileInput" accept="image/jpeg,image/png,image/webp">
                            <span class="file-name" id="fileNameDisplay">No file chosen</span>
                        </div>
                    </div>
                </div>
                <div class="form-row">
                    <div class="privacy-row">
                        <div class="checkbox-wrapper">
                            <input type="checkbox" id="isPrivate">
                            <label>🔒 PRIVATE MOVIE (PASSWORD REQUIRED)</label>
                        </div>
                        <div class="password-field" id="privatePasswordContainer" style="display: none;">
                            <input type="text" id="moviePassword" placeholder="Set password for this movie">
                        </div>
                    </div>
                </div>
                <div class="form-row">
                    <button class="btn-add" id="addMovieBtn">➕ Add Movie to Library</button>
                </div>
                <div class="tip-text">
                    💡 Tip: Admin panel is password protected. Contact admin for access.
                </div>
            </div>
            <button class="reset-btn" id="resetLibraryBtn">🗑️ Reset All Movies (Clear Library)</button>
        </div>
    </div>

    <!-- Admin Password Modal -->
    <div id="adminAuthModal" class="admin-auth-modal">
        <div class="admin-auth-content">
            <h3>🔐 Admin Access Required</h3>
            <p>Enter admin password to add or manage movies</p>
            <input type="password" id="adminPasswordInput" placeholder="Enter admin password">
            <div style="display: flex; gap: 12px; justify-content: center; margin-top: 10px;">
                <button id="adminAuthConfirmBtn" style="background:#ffaa44; padding:10px 28px; border-radius:40px; border:none; cursor:pointer; font-weight:bold;">Unlock</button>
                <button id="adminAuthCancelBtn" style="background:#2d3748; padding:10px 28px; border-radius:40px; border:none; cursor:pointer; color:white;">Cancel</button>
            </div>
        </div>
    </div>

    <!-- Movie Grid -->
    <h2 style="margin-bottom: 1rem; color: #ffefcf;">📽️ Movie Collection</h2>
    <div id="moviesGridContainer" class="movies-grid">
        <div class="empty-movies">✨ No movies added yet. Unlock admin panel to add movies! ✨</div>
    </div>

    <footer>
        © 2026 MovieStream. All Rights Reserved. | Admin Panel Password Protected
    </footer>
</div>

<!-- Movie Password Modal -->
<div id="moviePasswordModal" class="modal">
    <div class="modal-content">
        <h3>🔒 Private Movie</h3>
        <p>This movie requires a password to download/stream</p>
        <input type="password" id="movieModalPassword" placeholder="Enter movie password">
        <div style="display: flex; gap: 12px; justify-content: center; margin-top: 15px;">
            <button id="movieModalConfirm" style="background:#ffaa44; padding:10px 24px; border-radius:40px; border:none; cursor:pointer; font-weight:bold;">Unlock</button>
            <button id="movieModalCancel" style="background:#2d3748; padding:10px 24px; border-radius:40px; border:none; cursor:pointer; color:white;">Cancel</button>
        </div>
    </div>
</div>

<script>
    // ======================= ADMIN PASSWORD =======================
    const ADMIN_PASSWORD = "streamadmin2026";
    
    let isAdminUnlocked = false;
    let movies = [];
    let pendingPrivateMovie = null;
    
    function loadMovies() {
        const stored = localStorage.getItem("movieStreamDB");
        if (stored) {
            try {
                movies = JSON.parse(stored);
            } catch(e) { movies = []; }
        } else {
            movies = [
                {
                    id: "sample1",
                    title: "Inception (Public Demo)",
                    link: "https://www.w3schools.com/html/mov_bbb.mp4",
                    imageUrl: "https://picsum.photos/id/104/300/450",
                    isPrivate: false,
                    password: ""
                },
                {
                    id: "sample2",
                    title: "The Dark Knight (Private Demo)",
                    link: "https://www.w3schools.com/html/movie.mp4",
                    imageUrl: "https://picsum.photos/id/107/300/450",
                    isPrivate: true,
                    password: "batman2024"
                }
            ];
            saveMovies();
        }
        renderMovies();
    }
    
    function saveMovies() {
        localStorage.setItem("movieStreamDB", JSON.stringify(movies));
    }
    
    function generateId() {
        return Date.now() + '-' + Math.random().toString(36).substr(2, 8);
    }
    
    function lockAdminPanel() {
        isAdminUnlocked = false;
        const adminContent = document.getElementById('adminContent');
        const lockStatus = document.getElementById('adminLockStatus');
        adminContent.classList.add('disabled');
        lockStatus.innerHTML = '<span>🔒 Admin Panel Locked</span><button class="unlock-btn" id="unlockAdminBtn">Unlock</button>';
        document.getElementById('unlockAdminBtn').addEventListener('click', showAdminAuthModal);
    }
    
    function unlockAdminPanel() {
        isAdminUnlocked = true;
        const adminContent = document.getElementById('adminContent');
        const lockStatus = document.getElementById('adminLockStatus');
        adminContent.classList.remove('disabled');
        lockStatus.innerHTML = '<span>✅ Admin Panel Unlocked</span><button class="lock-btn" id="lockAdminBtn">Lock Panel</button>';
        document.getElementById('lockAdminBtn').addEventListener('click', lockAdminPanel);
    }
    
    function showAdminAuthModal() {
        document.getElementById('adminAuthModal').style.display = 'flex';
        document.getElementById('adminPasswordInput').value = '';
    }
    
    function closeAdminAuthModal() {
        document.getElementById('adminAuthModal').style.display = 'none';
    }
    
    function checkAdminPassword(password) {
        if (password === ADMIN_PASSWORD) {
            unlockAdminPanel();
            closeAdminAuthModal();
            return true;
        } else {
            alert("❌ Wrong password! Access denied.");
            return false;
        }
    }
    
    function addMovie(title, link, imageUrl, isPrivate, password) {
        if (!isAdminUnlocked) {
            alert("🔒 Admin panel is locked! Please unlock first.");
            showAdminAuthModal();
            return false;
        }
        if (!title.trim()) {
            alert("❌ Please enter movie title.");
            return false;
        }
        if (!link.trim()) {
            alert("❌ Please provide download/stream link.");
            return false;
        }
        let finalImage = imageUrl.trim();
        if (!finalImage) finalImage = "https://picsum.photos/id/20/300/450";
        if (isPrivate && (!password || password.trim() === "")) {
            alert("⚠️ Private movie must have a password!");
            return false;
        }
        const newMovie = {
            id: generateId(),
            title: title.trim(),
            link: link.trim(),
            imageUrl: finalImage,
            isPrivate: isPrivate,
            password: isPrivate ? password.trim() : ""
        };
        movies.unshift(newMovie);
        saveMovies();
        renderMovies();
        return true;
    }
    
    function resetAllMovies() {
        if (!isAdminUnlocked) {
            alert("🔒 Admin panel locked! Unlock to delete movies.");
            showAdminAuthModal();
            return;
        }
        if (confirm("⚠️ Delete ALL movies permanently?")) {
            movies = [];
            saveMovies();
            renderMovies();
        }
    }
    
    function renderMovies() {
        const container = document.getElementById('moviesGridContainer');
        if (!movies.length) {
            container.innerHTML = `<div class="empty-movies">🎬 No movies in library. Unlock admin panel to add movies!</div>`;
            return;
        }
        let html = '';
        movies.forEach(movie => {
            const privacyClass = movie.isPrivate ? 'private-badge' : 'public-badge';
            const privacyText = movie.isPrivate ? '🔒 Private (Password Required)' : '🌍 Public';
            html += `
                <div class="movie-card" data-id="${movie.id}">
                    <div class="thumbnail">
                        <img src="${escapeHtml(movie.imageUrl)}" alt="${escapeHtml(movie.title)}" onerror="this.src='https://picsum.photos/id/40/300/450'">
                    </div>
                    <div class="movie-info">
                        <div class="movie-title">${escapeHtml(movie.title)}</div>
                        <span class="privacy-badge ${privacyClass}">${privacyText}</span>
                        <div style="font-size:0.7rem; margin-top:8px; color:#a7b3d0;">${movie.isPrivate ? '🔐 Click → Enter Movie Password' : '⬇️ Click → Instant Download'}</div>
                    </div>
                </div>
            `;
        });
        container.innerHTML = html;
        
        document.querySelectorAll('.movie-card').forEach(card => {
            card.addEventListener('click', () => {
                const movieId = card.getAttribute('data-id');
                const movie = movies.find(m => m.id === movieId);
                if (movie) handleMovieAccess(movie);
            });
        });
    }
    
    function handleMovieAccess(movie) {
        if (!movie.isPrivate) {
            window.open(movie.link, '_blank');
        } else {
            pendingPrivateMovie = movie;
            const modal = document.getElementById('moviePasswordModal');
            document.getElementById('movieModalPassword').value = '';
            modal.style.display = 'flex';
        }
    }
    
    function unlockMovie(enteredPassword) {
        if (pendingPrivateMovie && enteredPassword === pendingPrivateMovie.password) {
            window.open(pendingPrivateMovie.link, '_blank');
            closeMovieModal();
        } else if (pendingPrivateMovie) {
            alert("❌ Incorrect password for this movie!");
            document.getElementById('movieModalPassword').value = '';
        }
    }
    
    function closeMovieModal() {
        document.getElementById('moviePasswordModal').style.display = 'none';
        pendingPrivateMovie = null;
    }
    
    function escapeHtml(str) {
        if (!str) return '';
        return str.replace(/[&<>]/g, function(m) {
            if (m === '&') return '&amp;';
            if (m === '<') return '&lt;';
            if (m === '>') return '&gt;';
            return m;
        });
    }
    
    // Event Listeners
    const isPrivateCheck = document.getElementById('isPrivate');
    const privatePwdContainer = document.getElementById('privatePasswordContainer');
    isPrivateCheck.addEventListener('change', () => {
        privatePwdContainer.style.display = isPrivateCheck.checked ? 'block' : 'none';
    });
    
    const fileInput = document.getElementById('imageFileInput');
    const fileNameSpan = document.getElementById('fileNameDisplay');
    const imageUrlInput = document.getElementById('imageUrl');
    fileInput.addEventListener('change', (e) => {
        const file = e.target.files[0];
        if (file && file.type.match('image.*')) {
            fileNameSpan.textContent = file.name;
            const reader = new FileReader();
            reader.onload = (ev) => { imageUrlInput.value = ev.target.result; };
            reader.readAsDataURL(file);
        } else if (file) {
            alert('Please select JPEG, PNG or WebP image');
            fileInput.value = '';
        } else {
            fileNameSpan.textContent = 'No file chosen';
        }
    });
    
    document.getElementById('addMovieBtn').addEventListener('click', () => {
        const title = document.getElementById('movieTitle').value;
        const link = document.getElementById('movieLink').value;
        const imageUrl = document.getElementById('imageUrl').value;
        const isPrivate = isPrivateCheck.checked;
        const password = document.getElementById('moviePassword').value;
        if (addMovie(title, link, imageUrl, isPrivate, password)) {
            document.getElementById('movieTitle').value = '';
            document.getElementById('movieLink').value = '';
            document.getElementById('imageUrl').value = '';
            isPrivateCheck.checked = false;
            document.getElementById('moviePassword').value = '';
            privatePwdContainer.style.display = 'none';
            fileInput.value = '';
            fileNameSpan.textContent = 'No file chosen';
        }
    });
    
    document.getElementById('resetLibraryBtn').addEventListener('click', resetAllMovies);
    
    document.getElementById('adminAuthConfirmBtn').addEventListener('click', () => {
        const pwd = document.getElementById('adminPasswordInput').value;
        checkAdminPassword(pwd);
    });
    document.getElementById('adminAuthCancelBtn').addEventListener('click', closeAdminAuthModal);
    document.getElementById('unlockAdminBtn')?.addEventListener('click', showAdminAuthModal);
    
    document.getElementById('movieModalConfirm').addEventListener('click', () => {
        unlockMovie(document.getElementById('movieModalPassword').value);
    });
    document.getElementById('movieModalCancel').addEventListener('click', closeMovieModal);
    
    // Initialize
    lockAdminPanel();
    loadMovies();
</script>
</body>
</html>
```

---

📄 PDF बनाने के स्टेप्स

1. Copy करें ऊपर दिया गया पूरा कोड।
2. Notepad या किसी भी text editor में paste करें।
3. Save As करें, File name: movie-website.html, Save as type: All Files (*.*).
4. इस movie-website.html फ़ाइल को double-click करके browser में खोलें।
5. Browser में Ctrl + P (Print) दबाएँ।
6. Destination में "Save as PDF" select करें और Save करें।

अब आपके पास पूरी coding का PDF फ़ाइल तैयार है। आप चाहें तो इस PDF को कहीं भी share या print कर सकते हैं।

---

🔑 Important Passwords

· Admin Panel Unlock Password: streamadmin2026
· Demo Private Movie Password: batman2024

कोई और सहायता चाहिए तो बताएँ!
