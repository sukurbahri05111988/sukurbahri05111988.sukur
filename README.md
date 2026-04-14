<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Sukur-Asyifa P.15 | Yuliana & Asep</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;600&family=Great+Vibes&display=swap" rel="stylesheet">
    <style>
        :root {
            --gold: #c5a059;
            --dark-gold: #9d7e3e;
            --cream: #f9f6f0;
            --charcoal: #2d2d2d;
        }
<script>
window.onload = function() {
    // Update countdown jika ada
    if (typeof updateCountdown === 'function') updateCountdown();

    // Ambil nama tamu dari parameter URL 'to'
    const name = new URLSearchParams(window.location.search).get('to');
    if (name) {
        const n = decodeURIComponent(name.replace(/\+/g, ' '));
        const g = document.getElementById('guest-name');
        const r = document.getElementById('rsvp-name');
        if (g) g.innerText = n;
        if (r) r.value = n;
    }
};
</script>
        body { 
            font-family: 'Inter', sans-serif; 
            background-color: var(--cream); 
            color: var(--charcoal); 
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        .font-serif { font-family: 'Playfair Display', serif; }
        .font-cursive { font-family: 'Great Vibes', cursive; }
        
        .hero-section {
            background: linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)), url('https://images.unsplash.com/photo-1519225421980-715cb0215aed?auto=format&fit=crop&w=1920&q=80');
            background-size: cover;
            background-position: center;
            background-attachment: scroll;
        }

        .fade-in { opacity: 0; transform: translateY(20px); transition: all 1s cubic-bezier(0.22, 1, 0.36, 1); }
        .fade-in.visible { opacity: 1; transform: translateY(0); }

        .float-btn {
            position: fixed;
            z-index: 1000;
            transition: all 0.3s ease;
        }
        
        #music-control {
            bottom: 90px;
            right: 20px;
            background: white;
            border: 1.5px solid var(--gold);
            border-radius: 50%;
            padding: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.1);
        }

        #wa-order {
            bottom: 25px;
            right: 20px;
            background: #25D366;
            color: white;
            box-shadow: 0 4px 15px rgba(0,0,0,0.2);
            border-radius: 9999px;
            padding: 12px 20px;
        }

        .gold-frame {
            border: 1px solid var(--gold);
            position: relative;
            padding: 1.5rem;
        }
        .gold-frame::before {
            content: '';
            position: absolute;
            top: 5px; left: 5px; right: 5px; bottom: 5px;
            border: 1px solid var(--gold);
            pointer-events: none;
        }

        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: var(--cream); }
        ::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 10px; }

        .overlay {
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background: var(--cream);
            z-index: 9999;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            transition: opacity 1.2s ease-in-out;
        }

        .modal {
            display: none;
            position: fixed;
            z-index: 10002;
            left: 0; top: 0; width: 100%; height: 100%;
            background-color: rgba(0,0,0,0.7);
            backdrop-filter: blur(5px);
            align-items: center;
            justify-content: center;
            padding: 20px;
        }

        @media (max-width: 380px) {
            .hero-title { font-size: 3.5rem !important; }
            .countdown-box { width: 65px !important; padding: 0.75rem 0.25rem !important; }
        }

        #admin-panel { display: none; }
    </style>
</head>
<body>

    <!-- Opening Overlay -->
    <div id="overlay" class="overlay text-center px-6">
        <div class="fade-in visible max-w-sm mx-auto">
            <p class="text-[10px] tracking-[0.5em] uppercase mb-6 text-gray-400 font-bold text-center">Walimatul 'Urs</p>
            <div class="mb-8">
                <svg class="w-16 h-16 mx-auto text-[#c5a059] opacity-80" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" stroke-width="1" d="M12 21l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.18L12 21z"></path>
                </svg>
            </div>
            <h1 class="font-cursive text-5xl md:text-6xl text-[#c5a059] mb-8 text-center leading-tight">Yuliana & Asep</h1>
            <div class="mb-10 p-6 bg-white shadow-sm rounded-3xl border border-gray-100 mx-auto">
                <p class="text-xs text-gray-400 italic mb-3 text-center text-pretty">Kepada Bapak/Ibu/Saudara/i:</p>
                <h2 id="guest-name" class="text-lg md:text-xl font-bold text-charcoal tracking-wide uppercase text-center">Tamu Undangan</h2>
            </div>
            <button onclick="openInvitation()" class="bg-[#c5a059] text-white px-10 py-4 rounded-full font-bold shadow-2xl tracking-[0.2em] text-xs uppercase hover:bg-[#9d7e3e] transition-all transform hover:scale-105 active:scale-95 text-center">
                Buka Undangan
            </button>
        </div>
    </div>

    <!-- Floating WhatsApp Order -->
    <a href="https://wa.me/6282279349646?text=Halo+Sukur,+saya+tertarik+memesan+undangan+web+seperti+Yuliana+dan+Asep" target="_blank" id="wa-order" class="float-btn hidden flex items-center gap-2 font-bold text-[10px] uppercase tracking-wider">
        <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M17.472 14.382c-.297-.149-1.758-.867-2.03-.967-.273-.099-.471-.148-.67.15-.197.297-.767.966-.94 1.164-.173.199-.347.223-.644.075-.297-.15-1.255-.463-2.39-1.475-.883-.788-1.48-1.761-1.653-2.059-.173-.297-.018-.458.13-.606.134-.133.298-.347.446-.52.149-.174.198-.298.298-.497.099-.198.05-.371-.025-.52-.075-.149-.669-1.612-.916-2.207-.242-.579-.487-.5-.669-.51-.173-.008-.371-.01-.57-.01-.198 0-.52.074-.792.372-.272.297-1.04 1.016-1.04 2.479 0 1.462 1.065 2.875 1.213 3.074.149.198 2.096 3.2 5.077 4.487.709.306 1.262.489 1.694.625.712.227 1.36.195 1.871.118.571-.085 1.758-.719 2.006-1.413.248-.694.248-1.289.173-1.413-.074-.124-.272-.198-.57-.347m-5.421 7.403h-.004a9.87 9.87 0 01-5.031-1.378l-.361-.214-3.741.982.998-3.648-.235-.374a9.86 9.86 0 01-1.51-5.26c.001-5.45 4.436-9.884 9.888-9.884 2.64 0 5.122 1.03 6.988 2.898a9.825 9.825 0 012.893 6.994c-.003 5.45-4.437 9.884-9.885 9.884m8.413-18.297A11.815 11.815 0 0012.05 0C5.495 0 .16 5.335.157 11.892c0 2.096.547 4.142 1.588 5.945L.057 24l6.305-1.654a11.882 11.882 0 005.683 1.448h.005c6.554 0 11.89-5.335 11.893-11.893a11.821 11.821 0 00-3.48-8.413Z"/></svg>
        Pesan Undangan
    </a>

    <!-- Music Control -->
    <div id="music-control" onclick="toggleMusic()" class="float-btn hidden">
        <svg id="music-on" class="w-5 h-5 text-[#c5a059]" fill="currentColor" viewBox="0 0 20 20"><path d="M18 3a1 1 0 00-1.196-.98l-10 2A1 1 0 006 5v9.13a4.5 4.5 0 102 3.87V7.951l8-1.6v6.179a4.5 4.5 0 102 3.87V3z"></path></svg>
        <svg id="music-off" class="w-5 h-5 text-gray-300 hidden" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path></svg>
    </div>
    
    <audio id="wedding-song" loop preload="auto">
        <source src="https://file.invi.id/audio/Denny-Caknan-Sampe-Tuwek.mp3" type="audio/mpeg">
    </audio>

    <div id="app-content">
        <!-- Hero Section -->
        <section class="hero-section h-[100vh] flex items-center justify-center text-white text-center relative overflow-hidden">
            <div class="fade-in px-6 w-full bg-black/30 py-12 backdrop-blur-[1px]">
                <p class="text-xs uppercase tracking-[0.5em] mb-4 font-bold">The Wedding Of</p>
                <h1 class="font-cursive hero-title text-6xl md:text-8xl mb-4 text-[#fdfcf8] leading-tight">Yuliana & Asep</h1>
                <div class="inline-block px-8 py-2 border-y border-white/40 mb-6">
                    <p class="text-lg md:text-xl font-light tracking-[0.3em] uppercase text-center">09 JUNI 2026</p>
                </div>
                <p class="text-[9px] uppercase tracking-widest font-bold text-gray-200">#YulianaAsepMenikah</p>
            </div>
        </section>

        <!-- Intro Ayat -->
        <section class="py-20 px-8 text-center bg-[#fdfcf8] text-center">
            <div class="fade-in max-w-2xl mx-auto text-center">
                <div class="mb-8 text-[#c5a059] flex justify-center">
                    <svg class="w-8 h-8" viewBox="0 0 24 24" fill="currentColor"><path d="M12,2L4.5,20.29L5.21,21L12,18L18.79,21L19.5,20.29L12,2Z"/></svg>
                </div>
                <p class="font-serif text-base md:text-lg italic leading-relaxed text-charcoal mb-8 px-2 text-center text-pretty">
                    "Dan di antara tanda-tanda kebesaran-Nya ialah Dia menciptakan pasangan-pasangan untukmu dari jenismu sendiri, agar kamu cenderung dan merasa tenteram kepadanya, dan Dia menjadikan di antaramu rasa kasih dan sayang."
                </p>
                <p class="font-bold text-[#c5a059] tracking-widest text-[10px] uppercase">( QS. Ar-Rum: 21 )</p>
            </div>
        </section>

        <!-- Mempelai Section -->
        <section class="py-16 bg-white px-8 text-center mx-auto">
            <div class="max-w-6xl mx-auto">
                <h2 class="font-serif text-2xl text-gray-800 uppercase tracking-widest mb-4">Kedua Mempelai</h2>
                <div class="w-16 h-[1px] bg-[#c5a059] mx-auto mb-12"></div>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-12 text-center">
                    <div class="fade-in mx-auto">
                        <div class="relative w-48 h-48 md:w-56 md:h-56 mx-auto mb-8 p-1 border border-[#c5a059] rounded-full overflow-hidden shadow-lg bg-[#fdfaf0] flex items-center justify-center">
                            <svg class="w-32 h-32 text-[#c5a059] opacity-30 mx-auto" fill="currentColor" viewBox="0 0 24 24"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.28 2 8.5 2 5.42 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.09C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.42 22 8.5c0 3.78-3.4 6.86-8.55 11.18L12 21.35z"/></svg>
                        </div>
                        <h2 class="font-cursive text-4xl text-[#c5a059] mb-4 text-center">Yuliana Nasrifah</h2>
                        <p class="text-[10px] text-gray-400 font-bold uppercase mb-3 text-center">Putri Tercinta Dari:</p>
                        <div class="font-serif text-lg text-gray-800 leading-tight">
                            <p class="font-bold">Bapak Nasrudin</p>
                            <p>& Ibu Sri Partini</p>
                        </div>
                    </div>
                    <div class="fade-in mx-auto">
                        <div class="relative w-48 h-48 md:w-56 md:h-56 mx-auto mb-8 p-1 border border-[#c5a059] rounded-full overflow-hidden shadow-lg bg-[#fdfaf0] flex items-center justify-center">
                            <svg class="w-32 h-32 text-[#c5a059] opacity-30 mx-auto" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2L4.5 20.29l.71.71L12 18l6.79 3 .71-.71L12 2z"/></svg>
                        </div>
                        <h2 class="font-cursive text-4xl text-[#c5a059] mb-4 text-center">Asep Kurniawan</h2>
                        <p class="text-[10px] text-gray-400 font-bold uppercase mb-3 text-center">Putra Tercinta Dari:</p>
                        <div class="font-serif text-lg text-gray-800 leading-tight text-center">
                            <p class="font-bold">Bapak Basirun</p>
                            <p>& Ibu Kasem</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Acara Section -->
        <section class="py-20 bg-[#f9f6f0] px-6 text-center">
            <h2 class="font-serif text-2xl text-gray-800 uppercase tracking-[0.2em] mb-3 text-center">Waktu & Lokasi</h2>
            <p class="text-[10px] italic text-[#c5a059] font-bold uppercase mb-12 text-center">Menjalin Janji Suci</p>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-8 max-w-4xl mx-auto">
                <div class="fade-in gold-frame bg-white shadow-md rounded-2xl p-6 text-center">
                    <h3 class="font-serif text-xl font-bold mb-6 text-gray-800 border-b pb-4 uppercase tracking-wider text-center">Akad Nikah</h3>
                    <div class="space-y-2">
                        <p class="text-sm text-gray-600 font-bold">Selasa, 09 Juni 2026</p>
                        <p class="text-sm text-gray-600">Pukul 08.00 WIB - Selesai</p>
                    </div>
                </div>
                <div class="fade-in gold-frame bg-white shadow-md rounded-2xl p-6 text-center">
                    <h3 class="font-serif text-xl font-bold mb-6 text-gray-800 border-b pb-4 uppercase tracking-wider text-center">Resepsi</h3>
                    <div class="space-y-2">
                        <p class="text-sm text-gray-600 font-bold">Selasa, 09 Juni 2026</p>
                        <p class="text-sm text-gray-600">Pukul 11.00 WIB - Selesai</p>
                    </div>
                </div>
            </div>
            
            <!-- Address Display & Location Button -->
            <div class="mt-12 bg-white p-8 rounded-3xl shadow-xl border-l-4 border-[#c5a059] max-w-4xl mx-auto text-center">
                <div class="mb-4">
                    <svg class="w-8 h-8 text-[#c5a059] mx-auto mb-2" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17.657 16.657L13.414 20.9a1.998 1.998 0 01-2.827 0l-4.244-4.243a8 8 0 1111.314 0z"></path><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15 11a3 3 0 11-6 0 3 3 0 016 0z"></path></svg>
                    <h3 class="font-serif text-xl font-bold text-gray-800 uppercase tracking-widest">Alamat Acara</h3>
                </div>
                <p class="text-sm text-gray-500 mb-8 leading-relaxed font-medium">
                    Desa Ringin Harjo RT.02 RW.03 <br> 
                    Kec. Selat Penuguan, Kab. Banyuasin
                </p>
                <a href="https://maps.app.goo.gl/23wDBzD7cu1Rq8PJ8" target="_blank" class="bg-[#c5a059] hover:bg-[#9d7e3e] px-10 py-4 rounded-full font-bold text-[10px] text-white uppercase tracking-[0.2em] shadow-lg transition-all transform active:scale-95 inline-flex items-center gap-2">
                    <svg class="w-4 h-4" fill="currentColor" viewBox="0 0 24 24"><path d="M12 2C8.13 2 5 5.13 5 9c0 5.25 7 13 7 13s7-7.75 7-13c0-3.87-3.13-7-7-7zm0 9.5a2.5 2.5 0 0 1 0-5 2.5 2.5 0 0 1 0 5z"/></svg>
                    Buka Lokasi Acara
                </a>
            </div>
        </section>

        <!-- Countdown -->
        <section class="py-24 bg-white text-center">
            <h2 class="font-serif text-2xl mb-12 text-gray-800 uppercase tracking-[0.3em]">Menanti Hari Bahagia</h2>
            <div class="flex justify-center flex-wrap gap-4 px-4 mx-auto">
                <div class="bg-[#f9f6f0] border-2 border-[#c5a059] p-5 rounded-3xl w-20 md:w-32 shadow-xl countdown-box">
                    <span id="days" class="text-2xl md:text-4xl font-bold text-[#c5a059] block text-center">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase font-bold text-gray-400">Hari</span>
                </div>
                <div class="bg-[#f9f6f0] border-2 border-[#c5a059] p-5 rounded-3xl w-20 md:w-32 shadow-xl countdown-box">
                    <span id="hours" class="text-2xl md:text-4xl font-bold text-[#c5a059] block text-center">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase font-bold text-gray-400">Jam</span>
                </div>
                <div class="bg-[#f9f6f0] border-2 border-[#c5a059] p-5 rounded-3xl w-20 md:w-32 shadow-xl countdown-box">
                    <span id="minutes" class="text-2xl md:text-4xl font-bold text-[#c5a059] block text-center">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase font-bold text-gray-400">Menit</span>
                </div>
                <div class="bg-[#f9f6f0] border-2 border-[#c5a059] p-5 rounded-3xl w-20 md:w-32 shadow-xl countdown-box">
                    <span id="seconds" class="text-2xl md:text-4xl font-bold text-[#c5a059] block text-center">00</span>
                    <span class="text-[8px] md:text-[10px] uppercase font-bold text-gray-400">Detik</span>
                </div>
            </div>
        </section>

        <!-- RSVP Form -->
        <section id="rsvp-section" class="py-20 bg-[#f9f6f0] px-6 text-center">
            <div class="max-w-xl mx-auto">
                <h2 class="font-serif text-2xl mb-10 text-gray-800 uppercase tracking-widest text-center text-pretty mx-auto">Konfirmasi Kehadiran</h2>
                <div class="bg-white p-8 rounded-[30px] shadow-inner border border-gray-100 text-center mx-auto">
                    <form id="attendance-form" class="space-y-6 text-left mx-auto">
                        <input type="text" id="rsvp-name" placeholder="Nama Lengkap" class="w-full p-4 rounded-2xl border border-gray-200 text-sm focus:ring-1 focus:ring-[#c5a059] outline-none" required>
                        <select id="rsvp-status" class="w-full p-4 rounded-2xl border border-gray-200 text-sm focus:ring-1 focus:ring-[#c5a059] outline-none" required>
                            <option value="">Pilih Kehadiran</option>
                            <option value="Hadir">Saya Akan Hadir</option>
                            <option value="Tidak Hadir">Maaf, Tidak Bisa Hadir</option>
                        </select>
                        <textarea id="rsvp-msg" placeholder="Pesan Singkat (Opsional)" rows="3" class="w-full p-4 rounded-2xl border border-gray-200 text-sm focus:ring-1 focus:ring-[#c5a059] outline-none"></textarea>
                        <button type="submit" id="submit-rsvp" class="bg-[#c5a059] w-full py-4 rounded-2xl font-bold text-white text-[10px] uppercase tracking-widest shadow-lg active:scale-95 transition-all text-center mx-auto disabled:bg-gray-300">
                            Simpan Konfirmasi
                        </button>
                    </form>
                    <div class="mt-12 text-center mx-auto">
                        <p class="text-[10px] font-bold text-gray-400 uppercase mb-6 tracking-widest text-center">Daftar Ucapan Tamu</p>
                        <div id="attendance-list" class="space-y-3 max-h-[300px] overflow-y-auto pr-2 custom-scrollbar text-left text-center">
                            <p class="text-center text-[10px] italic text-gray-300 mx-auto">Menghubungkan ke server...</p>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- Footer -->
        <footer class="py-20 bg-white text-center px-8 border-t border-gray-100 text-center mx-auto">
            <h2 class="font-cursive text-5xl text-[#c5a059] mb-10 text-center">Matur Nuwun</h2>
            <div class="space-y-8 mb-16 max-w-2xl mx-auto text-center">
                <p class="font-bold text-gray-300 tracking-[0.4em] uppercase text-[10px] text-center">Kami yang berbahagia,</p>
                <div class="grid grid-cols-1 md:grid-cols-2 gap-6 text-center">
                    <div class="p-6 bg-[#fcfbf9] rounded-2xl shadow-sm border border-[#c5a059]/10 text-center mx-auto w-full">
                        <p class="font-serif text-base font-bold text-charcoal uppercase mb-1">Kel. Bpk. Nasrudin</p>
                        <p class="text-[#c5a059] font-bold text-xs italic">& Ibu Sri Partini</p>
                    </div>
                    <div class="p-6 bg-[#fcfbf9] rounded-2xl shadow-sm border border-[#c5a059]/10 text-center mx-auto w-full">
                        <p class="font-serif text-base font-bold text-charcoal uppercase mb-1">Kel. Bpk. Basirun</p>
                        <p class="text-[#c5a059] font-bold text-xs italic">& Ibu Kasem</p>
                    </div>
                </div>
            </div>
            <div class="pt-10 border-t border-gray-100 text-center mx-auto">
                <h3 class="font-cursive text-3xl text-[#c5a059] mb-4 text-center">Yuliana & Asep</h3>
                <p class="text-[8px] text-gray-300 uppercase tracking-widest mb-2 text-center">&copy; 2026 Digital Invitation</p>
                <div class="text-[9px] text-gray-400 font-bold uppercase text-center mx-auto">Undangan ini dibuat oleh <span class="text-[#c5a059]">Sukur (082279349646)</span></div>
                <div class="mt-8">
                    <button onclick="toggleModal('login-modal')" class="bg-gray-50 text-gray-400 hover:text-[#c5a059] px-6 py-2 rounded-full text-[10px] font-bold uppercase tracking-widest transition-all shadow-sm mx-auto">Panel Admin Monitoring</button>
                </div>
            </div>
        </footer>
    </div>

    <!-- Admin Panel -->
    <div id="admin-panel" class="min-h-screen bg-gray-50 p-6 text-center mx-auto">
        <div class="max-w-4xl mx-auto text-center">
            <div class="flex justify-between items-center mb-8 mx-auto text-center">
                <h1 class="font-serif text-xl font-bold uppercase text-charcoal tracking-widest text-center">Dashboard Monitoring</h1>
                <button onclick="logoutAdmin()" class="text-[10px] font-bold text-red-500 uppercase px-4 py-2 border border-red-100 bg-white rounded-full text-center">Keluar</button>
            </div>
            <div class="grid grid-cols-3 gap-4 mb-8 text-center mx-auto">
                <div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100 text-center">
                    <p class="text-[8px] text-gray-400 uppercase font-bold mb-1 text-pretty">Total Tamu</p>
                    <h3 id="admin-stat-total" class="text-2xl font-bold text-center">0</h3>
                </div>
                <div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100 text-center">
                    <p class="text-[8px] text-green-400 uppercase font-bold mb-1 text-pretty">Hadir</p>
                    <h3 id="admin-stat-hadir" class="text-2xl font-bold text-green-500 text-center">0</h3>
                </div>
                <div class="bg-white p-4 rounded-2xl shadow-sm border border-gray-100 text-center">
                    <p class="text-[8px] text-red-400 uppercase font-bold mb-1 text-pretty">Absen</p>
                    <h3 id="admin-stat-tidak" class="text-2xl font-bold text-red-500 text-center">0</h3>
                </div>
            </div>
            <div class="bg-white rounded-2xl shadow-md overflow-hidden mx-auto text-center">
                <table class="w-full text-center text-xs mx-auto">
                    <thead class="bg-gray-50 text-gray-400 uppercase text-[9px] font-bold text-center">
                        <tr><th class="p-4">Nama Tamu</th><th class="p-4">Status</th><th class="p-4 text-pretty">Pesan</th></tr>
                    </thead>
                    <tbody id="admin-table-body" class="text-center mx-auto"></tbody>
                </table>
            </div>
        </div>
    </div>

    <!-- Login Modal -->
    <div id="login-modal" class="modal text-center">
        <div class="bg-white rounded-3xl p-8 max-w-sm w-full mx-auto relative shadow-2xl text-center">
            <button onclick="toggleModal('login-modal')" class="absolute top-5 right-5 text-gray-400"><svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l18 18"/></svg></button>
            <h3 class="text-lg font-bold mb-6 text-charcoal uppercase tracking-widest text-center">Login Admin</h3>
            <div class="space-y-4 text-center">
                <input type="text" id="login-user" placeholder="Username" class="w-full p-4 rounded-2xl border text-sm text-center focus:ring-1 focus:ring-[#c5a059] outline-none">
                <input type="password" id="login-pass" placeholder="Password" class="w-full p-4 rounded-2xl border text-sm text-center focus:ring-1 focus:ring-[#c5a059] outline-none">
                <button onclick="handleAdminLogin()" class="bg-[#c5a059] w-full py-4 rounded-2xl font-bold text-white text-[10px] uppercase text-center mx-auto">Masuk Monitoring</button>
            </div>
        </div>
    </div>

    <script type="module">
        // =======================
// SISTEM RSVP OFFLINE
// =======================

const form = document.getElementById("attendance-form");
const listContainer = document.getElementById("attendance-list");
const adminTable = document.getElementById("admin-table-body");

// ambil data
function getData() {
    return JSON.parse(localStorage.getItem("attendance")) || [];
}

// simpan data
function saveData(data) {
    localStorage.setItem("attendance", JSON.stringify(data));
}

// render ke tampilan
function renderData() {
    const data = getData();

    listContainer.innerHTML = "";
    adminTable.innerHTML = "";

    let hadir = 0;
    let tidak = 0;

    data.forEach(item => {
        // tampil user
        const el = document.createElement("div");
        el.className = "p-3 bg-gray-50 rounded-xl text-left";
        el.innerHTML = `
            <b>${item.nama}</b><br>
            <small>${item.status}</small><br>
            <i>${item.pesan || "-"}</i>
        `;
        listContainer.appendChild(el);

        // tampil admin
        const row = document.createElement("tr");
        row.innerHTML = `
            <td class="p-3">${item.nama}</td>
            <td class="p-3">${item.status}</td>
            <td class="p-3">${item.pesan || "-"}</td>
        `;
        adminTable.appendChild(row);

        if (item.status === "Hadir") hadir++;
        else tidak++;
    });

    document.getElementById("admin-stat-total").innerText = data.length;
    document.getElementById("admin-stat-hadir").innerText = hadir;
    document.getElementById("admin-stat-tidak").innerText = tidak;
}

// submit form
form.addEventListener("submit", function(e) {
    e.preventDefault();

    const nama = document.getElementById("rsvp-name").value;
    const status = document.getElementById("rsvp-status").value;
    const pesan = document.getElementById("rsvp-msg").value;

    let data = getData();

    data.push({
        nama,
        status,
        pesan,
        waktu: new Date().toISOString()
    });

    saveData(data);
    renderData();

    form.reset();
});

// pertama load
renderData();

function handleAdminLogin() {
    const user = document.getElementById("login-user").value;
    const pass = document.getElementById("login-pass").value;

    if (user === "admin" && pass === "123") {
        document.getElementById("admin-panel").style.display = "block";
        document.getElementById("app-content").style.display = "none";
        document.getElementById("login-modal").style.display = "none";
        renderData();
    } else {
        alert("Login salah!");
    }
}

function logoutAdmin() {
    document.getElementById("admin-panel").style.display = "none";
    document.getElementById("app-content").style.display = "block";
}

        const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
        const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';

        if (Object.keys(firebaseConfig).length > 0) {
            const app = initializeApp(firebaseConfig);
            const auth = getAuth(app);
            const db = getFirestore(app);
            let user = null;
            let dbStarted = false;

            const initAuth = async () => {
                try {
                    if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
                        await signInWithCustomToken(auth, __initial_auth_token);
                    } else {
                        await signInAnonymously(auth);
                    }
                } catch (err) {
                    console.error("Firebase Auth Error:", err);
                }
            };

            onAuthStateChanged(auth, (u) => {
                user = u;
                if (user && !dbStarted) {
                    dbStarted = true;
                    startDatabaseSystems(db, appId, user);
                }
            });

            initAuth();

            function startDatabaseSystems(firestore, currentAppId, currentUser) {
                const attendanceCol = collection(firestore, 'artifacts', currentAppId, 'public', 'data', 'attendance');

                onSnapshot(attendanceCol, (snapshot) => {
                    const listContainer = document.getElementById('attendance-list');
                    const adminTable = document.getElementById('admin-table-body');
                    if (!listContainer || !adminTable) return;
                    listContainer.innerHTML = '';
                    adminTable.innerHTML = '';
                    const entries = [];
                    snapshot.forEach(doc => entries.push(doc.data()));
                    entries.sort((a, b) => (b.timestamp?.seconds || 0) - (a.timestamp?.seconds || 0));
                    let hCount = 0, tCount = 0;
                    entries.forEach(entry => {
                        const isHadir = entry.status === 'Hadir';
                        if(isHadir) hCount++; else tCount++;
                        const div = document.createElement('div');
                        div.className = 'bg-white p-4 rounded-xl border-l-4 ' + (isHadir ? 'border-green-400' : 'border-red-400') + ' shadow-sm mb-3 mx-auto text-center';
                        div.innerHTML = `<div class="flex justify-between items-start mb-1 text-center mx-auto"><p class="font-bold text-gray-800 text-xs text-center">${entry.name}</p><span class="text-[8px] px-2 py-0.5 rounded-full ${isHadir ? 'bg-green-50 text-green-600' : 'bg-red-50 text-red-600'} font-bold uppercase">${entry.status}</span></div><p class="text-[10px] text-gray-500 italic text-center">"${entry.message || '...'}"</p>`;
                        listContainer.appendChild(div);
                        const tr = document.createElement('tr');
                        tr.className = 'border-b border-gray-50';
                        tr.innerHTML = `<td class="p-4 font-bold text-charcoal text-center">${entry.name}</td><td class="p-4 text-center"><span class="px-2 py-1 rounded-lg text-[9px] font-bold uppercase ${isHadir ? 'bg-green-50 text-green-600' : 'bg-red-50 text-red-600'}">${entry.status}</span></td><td class="p-4 text-[10px] text-gray-400 italic truncate max-w-[150px] text-center">${entry.message || '-'}</td>`;
                        adminTable.appendChild(tr);
                    });
                    document.getElementById('admin-stat-total').innerText = entries.length;
                    document.getElementById('admin-stat-hadir').innerText = hCount;
                    document.getElementById('admin-stat-tidak').innerText = tCount;
                    if (entries.length === 0) { listContainer.innerHTML = '<p class="text-center text-[10px] italic text-gray-300">Belum ada respon kehadiran.</p>'; }
                }, (err) => console.error("Snapshot Failed:", err));

                const form = document.getElementById('attendance-form');
                if (form) {
                    form.onsubmit = async (e) => {
                        e.preventDefault();
                        if (!currentUser) { alert("Koneksi belum siap. Mohon segarkan halaman."); return; }
                        const btn = document.getElementById('submit-rsvp');
                        const name = document.getElementById('rsvp-name').value;
                        const status = document.getElementById('rsvp-status').value;
                        const message = document.getElementById('rsvp-msg').value;
                        btn.disabled = true; btn.innerText = "MENYIMPAN...";
                        try {
                            await addDoc(attendanceCol, { name, status, message, timestamp: serverTimestamp(), uid: currentUser.uid });
                            form.reset(); alert("Terima kasih, konfirmasi Anda telah tersimpan.");
                        } catch (err) { alert("Gagal menyimpan. Coba lagi."); } finally { btn.disabled = false; btn.innerText = "SIMPAN KONFIRMASI"; }
                    };
                }
            }
        }
    </script>

    <script>
        function updateCountdown() {
            const weddingDate = new Date(2026, 5, 9, 8, 0, 0).getTime(); 
            const now = new Date().getTime();
            const dist = weddingDate - now;
            const elD = document.getElementById("days"), elH = document.getElementById("hours"), elM = document.getElementById("minutes"), elS = document.getElementById("seconds");
            if (!elD) return;
            if (dist < 0) { elD.innerText = "00"; elH.innerText = "00"; elM.innerText = "00"; elS.innerText = "00"; return; }
            elD.innerText = Math.floor(dist / (1000 * 60 * 60 * 24)).toString().padStart(2, '0');
            elH.innerText = Math.floor((dist % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60)).toString().padStart(2, '0');
            elM.innerText = Math.floor((dist % (1000 * 60 * 60)) / (1000 * 60)).toString().padStart(2, '0');
            elS.innerText = Math.floor((dist % (1000 * 60)) / 1000).toString().padStart(2, '0');
        }

        setInterval(updateCountdown, 1000);

        window.openInvitation = function() {
            document.getElementById('overlay').style.opacity = '0';
            setTimeout(() => {
                document.getElementById('overlay').style.display = 'none';
                document.getElementById('music-control').classList.remove('hidden');
                document.getElementById('wa-order').classList.remove('hidden');
                document.getElementById('wedding-song').play().catch(e => console.log("Play blocked"));
                const obs = new IntersectionObserver((es) => { es.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); }); }, { threshold: 0.1 });
                document.querySelectorAll('.fade-in').forEach(el => obs.observe(el));
            }, 1200);
        }

        window.toggleMusic = function() {
            const s = document.getElementById('wedding-song'), on = document.getElementById('music-on'), off = document.getElementById('music-off');
            if (s.paused) { s.play(); on.classList.remove('hidden'); off.classList.add('hidden'); } 
            else { s.pause(); on.classList.add('hidden'); off.classList.remove('hidden'); }
        }

        window.toggleModal = function(id) { const m = document.getElementById(id); if (m) m.style.display = (m.style.display === 'flex') ? 'none' : 'flex'; }

        window.handleAdminLogin = function() {
            if (document.getElementById('login-user').value === 'sukur' && document.getElementById('login-pass').value === '1988') {
                document.getElementById('app-content').style.display = 'none';
                document.getElementById('admin-panel').style.display = 'block';
                toggleModal('login-modal'); window.scrollTo(0,0);
            } else { alert("User/Pass Salah!"); }
        }

        window.logoutAdmin = function() { document.getElementById('app-content').style.display = 'block'; document.getElementById('admin-panel').style.display = 'none'; window.scrollTo(0,0); }

        window.onload = function() {
            updateCountdown();
            const name = new URLSearchParams(window.location.search).get('to');
            if (name) {
                const n = name.replace(/\+/g, ' ');
                const g = document.getElementById('guest-name');
                const r = document.getElementById('rsvp-name');
                if (g) g.innerText = n;
                if (r) r.value = n;
            }
        };
    </script>
</body>
</html>
