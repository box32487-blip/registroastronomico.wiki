 <!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Registro colectivo e informativo de fenómenos astronómicos</title>
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
<script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@3/dist/email.min.js"></script>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{font-family:'Linux Libertine',Georgia,'Times New Roman',serif;background:#fff;color:#202122;line-height:1.65;font-size:15px}
a{color:#0645ad;text-decoration:none}
a:hover{text-decoration:underline}
.top-bar{background:#f8f9fa;border-bottom:1px solid #a2a9b1;padding:8px 20px;display:flex;align-items:center;justify-content:space-between;flex-wrap:wrap;gap:12px;font-family:sans-serif;font-size:13px}
.top-bar-logo{display:flex;align-items:center;gap:10px;font-weight:bold;color:#202122;font-size:13px}
.top-bar-logo .logo-icon{font-size:1.8rem;color:#d4a017;position:relative}
.top-bar-logo .logo-icon .fa-search{font-size:1rem;position:absolute;bottom:-4px;right:-8px;color:#3366cc}
.top-bar-logo .logo-icon .fa-star{font-size:.7rem;position:absolute;top:-6px;left:-6px;color:#f0b400}
.auth-top-area{display:flex;align-items:center;gap:12px;flex-wrap:wrap;font-family:sans-serif;font-size:13px}
.auth-top-area input{padding:5px 10px;border:1px solid #a2a9b1;border-radius:2px;font-size:13px;background:#fff;width:130px}
.auth-top-area input[type=email]{width:170px}
.auth-top-area input:focus{outline:2px solid #3366cc;border-color:#3366cc}
.auth-top-area button{background:#3366cc;color:#fff;border:none;border-radius:2px;padding:6px 14px;cursor:pointer;font-size:13px;font-family:sans-serif}
.auth-top-area button:hover{background:#2a4f9c}
.auth-top-area .secondary-btn{background:#eaecf0;color:#202122;border:1px solid #a2a9b1}
.auth-top-area .secondary-btn:hover{background:#dcdfe4}
.logged-info{display:flex;align-items:center;gap:10px;font-family:sans-serif;font-size:13px;color:#202122}
.logged-info strong{color:#3366cc}
.logged-info .user-email{font-size:11px;color:#72777d;display:block}
.admin-badge{background:#b02a2a;color:#fff;padding:2px 8px;border-radius:10px;font-size:11px;font-weight:bold;letter-spacing:.5px}
.hidden{display:none!important}
.notif-btn{position:relative;background:#eaecf0!important;color:#202122!important;border:1px solid #a2a9b1!important;padding:6px 10px!important;font-size:13px!important;cursor:pointer}
.notif-btn:hover{background:#dcdfe4!important}
.notif-badge{position:absolute;top:-6px;right:-6px;background:#d73333;color:#fff;border-radius:50%;min-width:18px;height:18px;font-size:10px;font-weight:bold;display:flex;align-items:center;justify-content:center;padding:0 4px;border:2px solid #f8f9fa;font-family:sans-serif}
.notif-panel{position:fixed;top:55px;right:20px;width:380px;max-width:calc(100vw - 40px);max-height:500px;background:#fff;border:1px solid #a2a9b1;border-radius:4px;box-shadow:0 8px 30px rgba(0,0,0,.2);z-index:1000;display:flex;flex-direction:column;font-family:sans-serif;font-size:13px}
.notif-panel-header{padding:12px 15px;border-bottom:1px solid #eaecf0;display:flex;justify-content:space-between;align-items:center;background:#f8f9fa;border-radius:4px 4px 0 0}
.notif-panel-header h4{margin:0;font-size:14px;color:#202122;display:flex;align-items:center;gap:6px}
.notif-panel-header button{background:transparent;border:none;color:#72777d;cursor:pointer;font-size:12px;padding:4px 8px;border-radius:2px}
.notif-panel-header button:hover{background:#eaecf0;color:#202122}
.notif-list{flex:1;overflow-y:auto;padding:8px}
.notif-item{padding:10px 12px;border-bottom:1px solid #eaecf0;border-left:3px solid transparent;transition:.1s;cursor:pointer}
.notif-item:hover{background:#f8f9fa}
.notif-item.unread{background:#eaf3ff;border-left-color:#3366cc}
.notif-item .notif-title{font-weight:bold;color:#202122;margin-bottom:3px;display:flex;justify-content:space-between;align-items:center;gap:8px}
.notif-item .notif-title .notif-icon{font-size:14px;color:#3366cc}
.notif-item .notif-details{font-size:11px;color:#54595d;margin-top:2px}
.notif-item .notif-time{font-size:10px;color:#72777d;margin-top:4px;display:block}
.notif-empty{text-align:center;padding:40px 20px;color:#72777d;font-size:12px}
.notif-empty i{font-size:2rem;display:block;margin-bottom:10px;color:#c8ccd1}
.wiki-wrapper{max-width:1280px;margin:0 auto;padding:20px;display:flex;gap:25px;flex-wrap:wrap}
.sidebar{flex:0 0 280px;font-family:sans-serif;font-size:13px}
.sidebar h3{font-size:13px;color:#54595d;border-bottom:1px solid #a2a9b1;padding-bottom:5px;margin-bottom:10px;font-weight:normal}
.solar-system-panel{background:#0a0a1a;border:1px solid #2a2a4a;border-radius:6px;padding:8px;margin-bottom:15px;position:relative;overflow:hidden;box-shadow:0 0 20px rgba(30,30,80,.4) inset}
.solar-system-panel .panel-title{color:#8ab4f8;font-size:11px;font-family:sans-serif;text-align:center;margin-bottom:4px;letter-spacing:1px;text-transform:uppercase;opacity:.8}
.solar-system{position:relative;width:100%;height:280px;background:radial-gradient(ellipse at center,#0d0d2a 0%,#050510 100%);border-radius:4px;overflow:hidden}
.solar-system::before{content:'';position:absolute;inset:0;background-image:radial-gradient(1px 1px at 20% 30%,#fff,transparent),radial-gradient(1px 1px at 80% 10%,#fff,transparent),radial-gradient(1px 1px at 50% 80%,#fff,transparent),radial-gradient(1px 1px at 10% 70%,#fff,transparent),radial-gradient(1px 1px at 90% 60%,#fff,transparent),radial-gradient(1px 1px at 30% 50%,#fff,transparent),radial-gradient(1px 1px at 70% 40%,#fff,transparent),radial-gradient(1.5px 1.5px at 15% 15%,#fff,transparent),radial-gradient(1.5px 1.5px at 85% 85%,#fff,transparent),radial-gradient(1px 1px at 45% 20%,#fff,transparent),radial-gradient(1px 1px at 60% 90%,#fff,transparent);background-size:100% 100%;animation:twinkle 4s infinite alternate}
@keyframes twinkle{0%{opacity:.5}100%{opacity:1}}
.sun{position:absolute;width:26px;height:26px;background:radial-gradient(circle,#fff7a0 0%,#ffd700 30%,#ff8c00 70%,#ff4500 100%);border-radius:50%;left:50%;top:50%;transform:translate(-50%,-50%);box-shadow:0 0 20px #ffaa00,0 0 40px #ff8800,0 0 60px #ff4400;z-index:10;animation:sunPulse 3s infinite alternate}
@keyframes sunPulse{0%{box-shadow:0 0 15px #ffaa00,0 0 30px #ff8800,0 0 50px #ff4400}100%{box-shadow:0 0 25px #ffcc00,0 0 50px #ffaa00,0 0 80px #ff6600}}
.orbit{position:absolute;left:50%;top:50%;border-radius:50%;border:1px dashed rgba(255,255,255,.08);transform:translate(-50%,-50%);pointer-events:none}
.orbit-1{width:50px;height:50px}.orbit-2{width:80px;height:80px}.orbit-3{width:115px;height:115px}.orbit-4{width:155px;height:155px}.orbit-5{width:200px;height:200px}.orbit-6{width:250px;height:250px}
.planet{position:absolute;left:50%;top:50%;border-radius:50%;transform-origin:0 0}
.planet-mercury{width:6px;height:6px;background:radial-gradient(circle at 30% 30%,#d4c4a8,#8a7a5a);box-shadow:0 0 3px #d4c4a8;animation:orbit-1 4s linear infinite}
.planet-venus{width:9px;height:9px;background:radial-gradient(circle at 30% 30%,#ffe4a0,#e8a860);box-shadow:0 0 4px #ffe4a0;animation:orbit-2 6s linear infinite}
.planet-earth{width:10px;height:10px;background:radial-gradient(circle at 30% 30%,#6fb8ff,#2a7fff,#1a5fcc);box-shadow:0 0 4px #6fb8ff;animation:orbit-3 8s linear infinite}
.planet-mars{width:8px;height:8px;background:radial-gradient(circle at 30% 30%,#ff8a5a,#c0392b);box-shadow:0 0 3px #ff8a5a;animation:orbit-4 11s linear infinite}
.planet-jupiter{width:16px;height:16px;background:radial-gradient(circle at 30% 30%,#e8c88a,#b08a5a,#8a6a3a);box-shadow:0 0 5px #e8c88a;animation:orbit-5 15s linear infinite}
.planet-saturn{width:13px;height:13px;background:radial-gradient(circle at 30% 30%,#f0d890,#c8a860);box-shadow:0 0 4px #f0d890;animation:orbit-6 20s linear infinite}
.planet-saturn::after{content:'';position:absolute;width:22px;height:8px;border:1.5px solid #d4c890;border-radius:50%;left:-5px;top:2px;transform:rotate(-20deg);opacity:.7}
@keyframes orbit-1{from{transform:rotate(0) translateX(25px)}to{transform:rotate(360deg) translateX(25px)}}
@keyframes orbit-2{from{transform:rotate(0) translateX(40px)}to{transform:rotate(360deg) translateX(40px)}}
@keyframes orbit-3{from{transform:rotate(0) translateX(57px)}to{transform:rotate(360deg) translateX(57px)}}
@keyframes orbit-4{from{transform:rotate(0) translateX(77px)}to{transform:rotate(360deg) translateX(77px)}}
@keyframes orbit-5{from{transform:rotate(0) translateX(100px)}to{transform:rotate(360deg) translateX(100px)}}
@keyframes orbit-6{from{transform:rotate(0) translateX(125px)}to{transform:rotate(360deg) translateX(125px)}}
.search-panel{background:#f8f9fa;border:1px solid #a2a9b1;border-radius:2px;padding:12px 14px;margin-bottom:15px;font-family:sans-serif;font-size:13px}
.search-panel h4{font-size:13px;margin-bottom:8px;color:#202122;font-weight:bold;display:flex;align-items:center;gap:6px}
.search-panel .search-row{display:flex;flex-wrap:wrap;gap:6px;margin-bottom:6px}
.search-panel input,.search-panel select{padding:5px 8px;border:1px solid #a2a9b1;border-radius:2px;font-size:12px;font-family:sans-serif;background:#fff;flex:1 1 100px;min-width:80px}
.search-panel input:focus,.search-panel select:focus{outline:2px solid #3366cc;border-color:#3366cc}
.search-panel button{background:#3366cc;color:#fff;border:none;border-radius:2px;padding:5px 12px;cursor:pointer;font-size:12px;font-family:sans-serif}
.search-panel button:hover{background:#2a4f9c}
.search-panel button.secondary{background:#eaecf0;color:#202122;border:1px solid #a2a9b1}
.search-panel button.secondary:hover{background:#dcdfe4}
.search-results{margin-top:8px;max-height:220px;overflow-y:auto}
.search-result-item{padding:6px 8px;border-bottom:1px solid #eaecf0;cursor:pointer;border-radius:2px}
.search-result-item:hover{background:#eaf3ff}
.search-result-item strong{color:#3366cc}
.search-result-item .sr-meta{font-size:11px;color:#72777d;display:block}
.search-result-item .sr-snippet{font-size:11px;color:#54595d;display:block;margin-top:2px;font-style:italic}
.no-results{color:#72777d;font-size:12px;padding:4px 0}
.doc-list-sidebar{list-style:none}
.doc-list-sidebar li{margin-bottom:6px;padding:8px 10px;border-radius:2px;cursor:pointer;border-left:3px solid transparent;transition:.1s;word-wrap:break-word;background:#f8f9fa}
.doc-list-sidebar li:hover{background:#eaecf0}
.doc-list-sidebar li.active{background:#eaf3ff;border-left-color:#3366cc;font-weight:bold}
.doc-list-sidebar li .doc-meta{display:block;font-size:11px;color:#72777d;margin-top:3px}
.doc-list-sidebar li .doc-meta i{margin-right:2px}
.doc-list-sidebar li .doc-views{color:#3366cc;font-size:11px;font-weight:bold}
.doc-list-sidebar li .doc-owner-badge{display:inline-block;background:#eaf7ee;color:#1e7e34;padding:1px 5px;border-radius:8px;font-size:10px;font-weight:bold;margin-left:4px}
.doc-list-sidebar li .doc-new-badge{display:inline-block;background:#fff3cd;color:#856404;padding:1px 5px;border-radius:8px;font-size:10px;font-weight:bold;margin-left:4px}
.main-content{flex:1 1 600px;background:#fff;min-width:0}
.article-header{border-bottom:1px solid #a2a9b1;margin-bottom:15px;padding-bottom:5px}
.article-title{font-size:28px;font-weight:normal;color:#000;font-family:'Linux Libertine',Georgia,serif}
.article-author{font-size:13px;color:#54595d;font-family:sans-serif;margin-top:4px}
.article-datetime{font-size:12px;color:#72777d;font-family:sans-serif;margin-top:2px}
.article-views{font-size:12px;color:#3366cc;font-family:sans-serif;margin-top:4px;display:flex;align-items:center;gap:5px}
.article-views i{color:#d4a017}
.article-body{font-size:15px;line-height:1.7;margin-bottom:20px;white-space:pre-wrap;word-wrap:break-word}
.article-body mark{background:#ffe066;padding:1px 2px;border-radius:2px;color:#000;font-weight:bold;animation:markPulse 1.5s ease-out}
@keyframes markPulse{0%{background:#ffcc00;box-shadow:0 0 10px #ffcc00}100%{background:#ffe066;box-shadow:none}}
.article-images{margin:15px 0;display:flex;flex-wrap:wrap;gap:10px}
.article-image{max-width:100%}
.article-image img{max-width:100%;height:auto;border:1px solid #c8ccd1;border-radius:2px}
.tags-section{margin-top:25px;border-top:1px solid #eaecf0;padding-top:12px;font-family:sans-serif;font-size:13px}
.tag{display:inline-block;background:#eaecf0;color:#3366cc;padding:3px 10px;border-radius:12px;margin:3px 4px 3px 0;font-size:12px;cursor:pointer;border:1px solid #c8ccd1;transition:.1s}
.tag:hover{background:#d6e4f5;border-color:#3366cc}
.tag i{font-size:10px;margin-right:4px;opacity:.7}
.ownership-notice{background:#eaf3ff;border:1px solid #b8d4ff;border-radius:2px;padding:8px 12px;margin-top:10px;font-family:sans-serif;font-size:12px;color:#3366cc;display:flex;align-items:center;gap:8px}
.ownership-notice i{font-size:14px}
.ownership-notice.warning{background:#fef6e7;border-color:#f0c0c0;color:#b02a2a}
.ownership-notice.warning i{color:#b02a2a}
.editor-panel{background:#f8f9fa;border:1px solid #a2a9b1;border-radius:2px;padding:20px;margin-top:25px;font-family:sans-serif;font-size:14px}
.editor-panel h3{font-size:16px;font-weight:bold;margin-bottom:12px;color:#202122;border-bottom:1px solid #a2a9b1;padding-bottom:6px}
.editor-panel label{display:block;font-size:13px;font-weight:bold;margin-top:10px;margin-bottom:3px;color:#202122}
.editor-panel input[type=text],.editor-panel textarea,.editor-panel select{width:100%;padding:6px 10px;border:1px solid #a2a9b1;border-radius:2px;font-size:14px;font-family:sans-serif;background:#fff}
.editor-panel textarea{min-height:120px;resize:vertical}
.editor-panel input:focus,.editor-panel textarea:focus{outline:2px solid #3366cc;border-color:#3366cc}
.editor-panel .btn-row{margin-top:14px;display:flex;gap:8px;flex-wrap:wrap}
.btn-wiki{background:#3366cc;color:#fff;border:1px solid #3366cc;border-radius:2px;padding:6px 16px;cursor:pointer;font-size:14px;font-family:sans-serif}
.btn-wiki:hover{background:#2a4f9c}
.btn-wiki.secondary{background:#eaecf0;color:#202122;border:1px solid #a2a9b1}
.btn-wiki.secondary:hover{background:#dcdfe4}
.btn-wiki.danger{background:#d73333;border-color:#d73333}
.btn-wiki.danger:hover{background:#b02a2a}
.tag-edit-area{margin-top:6px;display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.tag-edit-area .tag{cursor:default}
.tag-edit-area .tag .remove-tag{cursor:pointer;margin-left:6px;color:#d73333;font-weight:bold}
.new-tag-input{width:140px!important;display:inline-block!important}
.image-slots{display:flex;flex-wrap:wrap;gap:12px;margin-top:8px}
.image-slot{width:130px;border:1px solid #c8ccd1;border-radius:3px;padding:6px;background:#fff;text-align:center;font-size:11px;font-family:sans-serif;position:relative}
.image-slot .slot-preview{width:100%;height:90px;background:#eaecf0;display:flex;align-items:center;justify-content:center;overflow:hidden;border-radius:2px;margin-bottom:5px}
.image-slot .slot-preview img{max-width:100%;max-height:100%;object-fit:cover}
.image-slot .slot-preview i{font-size:1.8rem;color:#a2a9b1}
.image-slot .slot-actions{display:flex;gap:3px;justify-content:center;flex-wrap:wrap}
.image-slot .slot-actions button{font-size:10px;padding:2px 6px;border-radius:2px;border:1px solid #a2a9b1;background:#eaecf0;cursor:pointer;font-family:sans-serif}
.image-slot .slot-actions button:hover{background:#dcdfe4}
.image-slot .slot-actions button.del{background:#fdeaea;color:#b02a2a;border-color:#e0b4b4}
.image-slot .slot-actions button.del:hover{background:#f8d7d7}
.image-slot .slot-number{position:absolute;top:3px;left:3px;background:#3366cc;color:#fff;font-size:10px;border-radius:50%;width:18px;height:18px;display:flex;align-items:center;justify-content:center;font-weight:bold}
.image-slot .slot-size-row{margin-top:4px;display:flex;gap:3px;align-items:center;justify-content:center}
.image-slot .slot-size-row select{font-size:10px;padding:1px 3px;border:1px solid #a2a9b1;border-radius:2px;font-family:sans-serif;width:auto}
.image-slot .slot-size-row label{font-size:10px;margin:0;font-weight:normal}
.admin-panel{background:#fdf2f2;border:1px solid #d73333;border-radius:2px;padding:20px;margin-top:25px;font-family:sans-serif;font-size:14px}
.admin-panel h3{font-size:16px;font-weight:bold;margin-bottom:12px;color:#b02a2a;border-bottom:1px solid #e0b4b4;padding-bottom:6px;display:flex;align-items:center;gap:8px}
.admin-panel label{display:block;font-size:13px;font-weight:bold;margin-top:10px;margin-bottom:3px;color:#202122}
.admin-panel input[type=text],.admin-panel textarea{width:100%;padding:6px 10px;border:1px solid #c8a2a2;border-radius:2px;font-size:14px;font-family:sans-serif;background:#fff}
.admin-panel textarea{min-height:120px;resize:vertical}
.admin-panel input:focus,.admin-panel textarea:focus{outline:2px solid #d73333;border-color:#d73333}
.admin-panel .btn-row{margin-top:14px;display:flex;gap:8px;flex-wrap:wrap}
.admin-panel .btn-wiki{background:#d73333;border-color:#d73333}
.admin-panel .btn-wiki:hover{background:#b02a2a}
.message{padding:8px 12px;border-radius:2px;margin-top:10px;font-size:13px}
.message.error{background:#fef6e7;color:#b02a2a;border:1px solid #f0c0c0}
.message.success{background:#eaf7ee;color:#1e7e34;border:1px solid #b8dfc4}
.message.info{background:#eaf3ff;color:#3366cc;border:1px solid #b8d4ff}
.empty-state{text-align:center;padding:40px 20px;color:#72777d;font-family:sans-serif;font-size:14px}
.footer-wiki{text-align:center;padding:20px;font-size:12px;color:#72777d;font-family:sans-serif;border-top:1px solid #eaecf0;margin-top:30px}
.admin-tag{display:inline-block;background:#b02a2a;color:#fff;padding:1px 6px;border-radius:8px;font-size:10px;margin-left:6px;vertical-align:middle}
.owner-tag{display:inline-block;background:#1e7e34;color:#fff;padding:1px 6px;border-radius:8px;font-size:10px;margin-left:6px;vertical-align:middle}
.revision-list{list-style:none;margin-top:10px}
.revision-list li{padding:6px 8px;border-bottom:1px solid #f0c0c0;font-size:12px;display:flex;justify-content:space-between;align-items:center;flex-wrap:wrap;gap:6px}
.revision-list li .rev-info{color:#202122}
.revision-list li .rev-actions{display:flex;gap:4px}
.revision-list li .rev-actions button{background:#eaecf0;border:1px solid #a2a9b1;border-radius:2px;padding:2px 8px;cursor:pointer;font-size:11px;font-family:sans-serif;color:#202122}
.revision-list li .rev-actions button:hover{background:#dcdfe4}
.revision-list li .rev-actions button.del{color:#d73333}
.views-badge{display:inline-block;background:#eaf3ff;color:#3366cc;padding:1px 6px;border-radius:8px;font-size:10px;font-weight:bold;margin-left:6px}
.views-badge i{font-size:9px;margin-right:2px}
@media(max-width:700px){.sidebar{flex:1 1 100%}.main-content{flex:1 1 100%}.auth-top-area input[type=email]{width:130px}.notif-panel{right:10px;left:10px;width:auto}}
</style>
</head>
<body>

<!-- BARRA SUPERIOR -->
<div class="top-bar">
    <div class="top-bar-logo">
        <span class="logo-icon">
            <i class="fas fa-hand-paper"></i>
            <i class="fas fa-search"></i>
            <i class="fas fa-star"></i>
        </span>
        <span>Registro colectivo e informativo de fenómenos astronómicos</span>
    </div>
    <div class="auth-top-area" id="authTopArea">
        <div id="loginTopForm" style="display:flex;align-items:center;gap:8px;flex-wrap:wrap;">
            <input type="text" id="loginUser" placeholder="Usuario" autocomplete="username">
            <input type="password" id="loginPass" placeholder="Contraseña" autocomplete="current-password">
            <button id="btnLoginTop">Ingresar</button>
            <button id="btnShowRegister" class="secondary-btn">Registrarse</button>
        </div>
        <div id="registerTopForm" class="hidden" style="display:flex;align-items:center;gap:6px;flex-wrap:wrap;">
            <input type="text" id="registerUser" placeholder="Usuario" autocomplete="username">
            <input type="email" id="registerEmail" placeholder="Correo electrónico" autocomplete="email">
            <input type="password" id="registerPass" placeholder="Contraseña" autocomplete="new-password">
            <button id="btnRegisterTop">Crear cuenta</button>
            <button id="btnCancelRegister" class="secondary-btn">Cancelar</button>
        </div>
        <div id="loggedTopInfo" class="logged-info hidden">
            <i class="fas fa-user-circle" style="font-size:18px;color:#3366cc;"></i>
            <span>
                Sesión: <strong id="loggedUsername"></strong>
                <span class="user-email" id="loggedUserEmail"></span>
            </span>
            <span id="adminBadgeTop" class="admin-badge hidden">ADMIN</span>
            <button id="btnNotifications" class="notif-btn" title="Notificaciones">
                <i class="fas fa-bell"></i>
                <span id="notifBadge" class="notif-badge hidden">0</span>
            </button>
            <button id="btnLogoutTop" class="secondary-btn" style="padding:4px 10px;">Salir</button>
        </div>
        <div id="authMessage" class="message hidden" style="margin:0;padding:4px 10px;font-size:12px;"></div>
    </div>
</div>

<!-- PANEL DE NOTIFICACIONES -->
<div id="notifPanel" class="notif-panel hidden">
    <div class="notif-panel-header">
        <h4><i class="fas fa-bell"></i> Notificaciones</h4>
        <div>
            <button id="btnMarkAllRead" title="Marcar todas como leídas"><i class="fas fa-check-double"></i> Leídas</button>
            <button id="btnCloseNotif" title="Cerrar"><i class="fas fa-times"></i></button>
        </div>
    </div>
    <div class="notif-list" id="notifList">
        <div class="notif-empty"><i class="fas fa-bell-slash"></i>Sin notificaciones</div>
    </div>
</div>

<!-- CONTENIDO PRINCIPAL -->
<div class="wiki-wrapper">
    <aside class="sidebar">
        <div class="solar-system-panel">
            <div class="panel-title">Sistema Solar</div>
            <div class="solar-system">
                <div class="orbit orbit-1"></div>
                <div class="orbit orbit-2"></div>
                <div class="orbit orbit-3"></div>
                <div class="orbit orbit-4"></div>
                <div class="orbit orbit-5"></div>
                <div class="orbit orbit-6"></div>
                <div class="sun"></div>
                <div class="planet planet-mercury"></div>
                <div class="planet planet-venus"></div>
                <div class="planet planet-earth"></div>
                <div class="planet planet-mars"></div>
                <div class="planet planet-jupiter"></div>
                <div class="planet planet-saturn"></div>
            </div>
        </div>
        <div class="search-panel">
            <h4><i class="fas fa-search-plus"></i> Buscador avanzado</h4>
            <div class="search-row"><input type="text" id="searchQuery" placeholder="Palabra clave..."></div>
            <div class="search-row">
                <select id="searchField">
                    <option value="all">Todo</option>
                    <option value="title">Título</option>
                    <option value="content">Contenido</option>
                    <option value="tags">Etiquetas</option>
                    <option value="author">Autor</option>
                </select>
                <select id="searchSort">
                    <option value="relevance">Relevancia</option>
                    <option value="title">Título (A-Z)</option>
                    <option value="author">Autor (A-Z)</option>
                </select>
            </div>
            <div class="search-row">
                <button id="btnSearch"><i class="fas fa-search"></i> Buscar</button>
                <button id="btnClearSearch" class="secondary">Limpiar</button>
            </div>
            <div id="searchResults" class="search-results"></div>
        </div>
        <h3><i class="fas fa-list-ul"></i> Títulos de ediciones</h3>
        <ul class="doc-list-sidebar" id="docListSidebar"></ul>
    </aside>
    <main class="main-content" id="mainContent">
        <div id="articleView"></div>
        <div id="editorPanel" class="editor-panel hidden">
            <h3><i class="fas fa-edit"></i> Editar documento</h3>
            <label for="editTitle">Título</label>
            <input type="text" id="editTitle" placeholder="Título del fenómeno">
            <label for="editContent">Contenido</label>
            <textarea id="editContent" placeholder="Describe el fenómeno astronómico..."></textarea>
            <label>Etiquetas (palabras clave)</label>
            <div class="tag-edit-area" id="editTagsContainer"></div>
            <div style="margin-top:6px;display:flex;gap:6px;align-items:center;">
                <input type="text" id="newTagInput" placeholder="Nueva etiqueta" class="new-tag-input">
                <button class="btn-wiki secondary" id="btnAddTag" style="padding:4px 10px;font-size:13px;">Añadir</button>
            </div>
            <label>Imágenes (máximo 3)</label>
            <div id="imageSlots" class="image-slots"></div>
            <div style="margin-top:8px;display:flex;gap:8px;align-items:center;flex-wrap:wrap;">
                <input type="file" id="editImageUpload" accept="image/*" style="width:auto;" disabled>
                <span id="imageLimitMsg" style="font-size:12px;color:#72777d;">0/3 imágenes</span>
            </div>
            <div class="btn-row">
                <button class="btn-wiki" id="btnSaveEdit"><i class="fas fa-save"></i> Guardar cambios</button>
                <button class="btn-wiki secondary" id="btnCancelEdit">Cancelar</button>
            </div>
            <div id="editMessage" class="message hidden"></div>
        </div>
        <div id="adminPanel" class="admin-panel hidden">
            <h3><i class="fas fa-shield-alt"></i> Administrador Técnico Lingüístico</h3>
            <p style="font-size:12px;color:#72777d;margin-bottom:10px;">Panel exclusivo para corrección, modificación y eliminación de contenido. Los cambios quedan registrados con fecha y hora.</p>
            <label for="adminTitle">Título (corregido)</label>
            <input type="text" id="adminTitle" placeholder="Título corregido">
            <label for="adminContent">Contenido (corregido)</label>
            <textarea id="adminContent" placeholder="Contenido corregido..."></textarea>
            <label for="adminReason">Motivo de la corrección</label>
            <input type="text" id="adminReason" placeholder="Ej: Corrección ortográfica, precisión técnica...">
            <div class="btn-row">
                <button class="btn-wiki" id="btnAdminSave"><i class="fas fa-check"></i> Aplicar corrección</button>
                <button class="btn-wiki secondary" id="btnAdminCancel">Cancelar</button>
                <button class="btn-wiki danger" id="btnAdminDelete"><i class="fas fa-trash"></i> Eliminar documento</button>
            </div>
            <div id="adminMessage" class="message hidden"></div>
            <h4 style="margin-top:20px;font-size:14px;color:#b02a2a;"><i class="fas fa-history"></i> Historial de revisiones</h4>
            <ul class="revision-list" id="revisionList"></ul>
        </div>
        <div id="newDocArea" class="hidden" style="margin-top:20px;">
            <button class="btn-wiki" id="btnNewDoc"><i class="fas fa-plus"></i> Crear nuevo documento</button>
        </div>
    </main>
</div>
<div class="footer-wiki">
    <i class="fas fa-globe"></i> Registro colectivo e informativo de fenómenos astronómicos · Contenido visible para todos · Solo el autor puede editar su publicación · Notificaciones por correo · Conectado a la World Wide Web
</div>

<script>
(function(){
    // CONFIGURACIÓN EMAILJS
    var EMAILJS_ENABLED=false;
    var EMAILJS_PUBLIC_KEY='TU_PUBLIC_KEY';
    var EMAILJS_SERVICE_ID='TU_SERVICE_ID';
    var EMAILJS_TEMPLATE_ID='TU_TEMPLATE_ID';
    if(EMAILJS_ENABLED&&window.emailjs){try{emailjs.init(EMAILJS_PUBLIC_KEY);}catch(e){console.warn(e);}}

    // CONSTANTES
    var STORAGE_USERS='astro_users_v9';
    var STORAGE_DOCS='astro_docs_v9';
    var STORAGE_CURRENT_USER='astro_current_user_v9';
    var STORAGE_REVISIONS='astro_revisions_v9';
    var STORAGE_NOTIFICATIONS='astro_notifications_v9';
    var STORAGE_EMAILS_SENT='astro_emails_sent_v9';
    var ADMIN_USERNAME='admin_linguistico';
    var ADMIN_PASSWORD='admin123';
    var ADMIN_EMAIL='admin@astro.local';
    var MAX_IMAGES=3;

    // ESTADO
    var rawUsers=JSON.parse(localStorage.getItem(STORAGE_USERS));
    var users;
    if(rawUsers&&typeof rawUsers==='object'){
        users={};var needsMigration=false;
        Object.keys(rawUsers).forEach(function(k){
            if(typeof rawUsers[k]==='string'){users[k]={password:rawUsers[k],email:k+'@astro.local'};needsMigration=true;}
            else{users[k]=rawUsers[k];}
        });
        if(needsMigration)saveUsers();
    }else{
        users={'cosmos':{password:'1234',email:'cosmos@astro.local'},'estelar':{password:'1234',email:'estelar@astro.local'}};
    }
    if(!users[ADMIN_USERNAME]){users[ADMIN_USERNAME]={password:ADMIN_PASSWORD,email:ADMIN_EMAIL};saveUsers();}

    var rawDocs=JSON.parse(localStorage.getItem(STORAGE_DOCS));
    var documents;
    if(rawDocs&&Array.isArray(rawDocs)){
        documents=rawDocs.map(function(d){
            if(!d.images){d.images=[];if(d.image)d.images.push({data:d.image,size:d.imageSize||120});}
            if(!d.editedAt)d.editedAt=new Date().toISOString();
            if(typeof d.visits!=='number')d.visits=0;
            if(!d.author)d.author=d.lastEditedBy||'desconocido';
            return d;
        });
    }else{
        documents=[
            {id:'doc1',title:'Eclipse lunar total',content:'Un eclipse lunar total ocurre cuando la Tierra se interpone entre el Sol y la Luna, proyectando su sombra sobre la Luna. Este fenómeno puede durar varias horas y es visible desde cualquier lugar de la noche terrestre.',author:'cosmos',lastEditedBy:'cosmos',editedAt:new Date(Date.now()-86400000).toISOString(),tags:['eclipse','luna','sombra'],images:[],imageSize:120,visits:0},
            {id:'doc2',title:'Lluvia de meteoros Perseidas',content:'Las Perseidas son una lluvia de meteoros que ocurre cada año entre julio y agosto. Provienen del cometa Swift-Tuttle y son especialmente visibles en el hemisferio norte.',author:'estelar',lastEditedBy:'estelar',editedAt:new Date(Date.now()-43200000).toISOString(),tags:['meteoros','perseidas','cometa'],images:[],imageSize:120,visits:0}
        ];
    }

    var revisions=JSON.parse(localStorage.getItem(STORAGE_REVISIONS))||{};
    var notifications=JSON.parse(localStorage.getItem(STORAGE_NOTIFICATIONS))||{};
    var emailsSent=JSON.parse(localStorage.getItem(STORAGE_EMAILS_SENT))||{};
    var currentUser=localStorage.getItem(STORAGE_CURRENT_USER)||null;
    var activeDocId=documents.length>0?documents[0].id:null;
    var isEditing=false;
    var isAdminMode=false;
    var activeSearchTerm='';

    // HELPERS
    function saveUsers(){localStorage.setItem(STORAGE_USERS,JSON.stringify(users));}
    function saveDocs(){localStorage.setItem(STORAGE_DOCS,JSON.stringify(documents));}
    function saveRevisions(){localStorage.setItem(STORAGE_REVISIONS,JSON.stringify(revisions));}
    function saveNotifications(){localStorage.setItem(STORAGE_NOTIFICATIONS,JSON.stringify(notifications));}
    function saveEmailsSent(){localStorage.setItem(STORAGE_EMAILS_SENT,JSON.stringify(emailsSent));}
    function saveCurrentUser(){if(currentUser)localStorage.setItem(STORAGE_CURRENT_USER,currentUser);else localStorage.removeItem(STORAGE_CURRENT_USER);}
    function getActiveDoc(){return documents.find(function(d){return d.id===activeDocId;})||null;}
    function escapeHtml(text){if(!text)return '';var div=document.createElement('div');div.textContent=text;return div.innerHTML;}
    function showMessage(elId,text,type){var el=document.getElementById(elId);if(!el)return;el.textContent=text;el.className='message '+type;el.classList.remove('hidden');setTimeout(function(){el.classList.add('hidden');},5000);}
    function isAdmin(){return currentUser===ADMIN_USERNAME;}
    function getUserEmail(username){return users[username]?users[username].email:'';}
    function isValidEmail(email){return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);}
    function isDocOwner(doc){if(!doc||!currentUser)return false;return doc.author===currentUser;}
    function formatDateTime(iso){if(!iso)return '—';var d=new Date(iso);return d.toLocaleString('es-ES',{day:'2-digit',month:'2-digit',year:'numeric',hour:'2-digit',minute:'2-digit',second:'2-digit'});}
    function formatRelativeTime(iso){if(!iso)return '';var diff=Date.now()-new Date(iso).getTime();var mins=Math.floor(diff/60000);if(mins<1)return 'ahora mismo';if(mins<60)return 'hace '+mins+' min';var hours=Math.floor(mins/60);if(hours<24)return 'hace '+hours+' h';var days=Math.floor(hours/24);if(days<7)return 'hace '+days+' d';return formatDateTime(iso);}
    function addRevision(docId,action,details){if(!revisions[docId])revisions[docId]=[];revisions[docId].unshift({timestamp:new Date().toISOString(),action:action,user:currentUser,details:details||''});if(revisions[docId].length>30)revisions[docId]=revisions[docId].slice(0,30);saveRevisions();}
    function registerVisit(doc){if(!doc)return;doc.visits=(doc.visits||0)+1;saveDocs();}
    function highlightContent(text,term){if(!text)return '';var escaped=escapeHtml(text);if(!term)return escaped;var regex=new RegExp('('+term.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+')','gi');return escaped.replace(regex,'<mark>$1</mark>');}

    // NOTIFICACIONES
    function sendEmailNotification(toEmail,subject,body,type){
        if(EMAILJS_ENABLED&&window.emailjs){try{emailjs.send(EMAILJS_SERVICE_ID,EMAILJS_TEMPLATE_ID,{to_email:toEmail,subject:subject,message:body}).then(function(){console.log('✅ Correo enviado a',toEmail);}).catch(function(err){console.warn('❌ Error EmailJS:',err);});}catch(e){console.warn(e);}}
        if(!emailsSent[toEmail])emailsSent[toEmail]=[];
        emailsSent[toEmail].unshift({id:'email'+Date.now()+Math.random().toString(36).substr(2,5),subject:subject,body:body,timestamp:new Date().toISOString(),type:type});
        if(emailsSent[toEmail].length>50)emailsSent[toEmail]=emailsSent[toEmail].slice(0,50);
        saveEmailsSent();
        console.log('📧 CORREO SIMULADO → '+toEmail+'\nAsunto: '+subject+'\n'+body+'\n---');
    }
    function createNotification(username,title,message,type,docId){
        if(!notifications[username])notifications[username]=[];
        var notif={id:'notif'+Date.now()+Math.random().toString(36).substr(2,5),title:title,message:message,timestamp:new Date().toISOString(),read:false,type:type,docId:docId||null};
        notifications[username].unshift(notif);
        if(notifications[username].length>50)notifications[username]=notifications[username].slice(0,50);
        saveNotifications();
        if(currentUser===username){updateNotificationBadge();renderNotificationList();}
        return notif;
    }
    function notifyAllUsersNewPublication(doc,authorUsername){
        Object.keys(users).forEach(function(username){
            if(username===authorUsername)return;
            if(username===ADMIN_USERNAME)return;
            var email=getUserEmail(username);
            if(!email)return;
            createNotification(username,'Nueva publicación astronómica','"'+doc.title+'" por '+authorUsername,'new_publication',doc.id);
            sendEmailNotification(email,'🌌 Nueva publicación en Registro Astronómico','Hola '+username+',\n\nSe ha publicado un nuevo documento:\n\n"'+doc.title+'"\nAutor: '+authorUsername+'\n\nSaludos.',"new_publication");
        });
    }
    function notifyUserAboutAdminChange(doc,adminReason){
        var ownerUsername=doc.author;
        if(!ownerUsername||ownerUsername===ADMIN_USERNAME)return;
        var email=getUserEmail(ownerUsername);
        if(!email)return;
        createNotification(ownerUsername,'Corrección administrativa en tu documento','"'+doc.title+'" — Motivo: '+adminReason,'admin_correction',doc.id);
        sendEmailNotification(email,'🛡️ Corrección administrativa en tu documento','Hola '+ownerUsername+',\n\nEl administrador ha corregido tu documento:\n\n"'+doc.title+'"\n\nMotivo: '+adminReason+'\n\nSaludos.','admin_correction');
    }
    function updateNotificationBadge(){
        var badge=document.getElementById('notifBadge');var btn=document.getElementById('btnNotifications');
        if(!badge||!btn)return;
        if(!currentUser){badge.classList.add('hidden');return;}
        var userNotifs=notifications[currentUser]||[];
        var unread=userNotifs.filter(function(n){return !n.read;}).length;
        if(unread>0){badge.textContent=unread>99?'99+':unread;badge.classList.remove('hidden');}
        else{badge.classList.add('hidden');}
    }
    function renderNotificationList(){
        var list=document.getElementById('notifList');if(!list)return;
        if(!currentUser){list.innerHTML='<div class="notif-empty"><i class="fas fa-bell-slash"></i>Inicia sesión para ver notificaciones</div>';return;}
        var userNotifs=notifications[currentUser]||[];
        if(userNotifs.length===0){list.innerHTML='<div class="notif-empty"><i class="fas fa-bell-slash"></i>Sin notificaciones</div>';return;}
        list.innerHTML='';
        userNotifs.forEach(function(notif){
            var item=document.createElement('div');
            item.className='notif-item'+(notif.read?'':' unread');
            var iconMap={'new_publication':'fa-newspaper','admin_correction':'fa-shield-alt','welcome':'fa-user-check','edit':'fa-edit'};
            var icon=iconMap[notif.type]||'fa-bell';
            item.innerHTML='<div class="notif-title"><span><i class="fas '+icon+' notif-icon"></i> '+escapeHtml(notif.title)+'</span>'+(notif.read?'':'<span style="font-size:9px;color:#d73333;font-weight:bold;">● NUEVA</span>')+'</div><div class="notif-details">'+escapeHtml(notif.message)+'</div><span class="notif-time">'+formatRelativeTime(notif.timestamp)+'</span>';
            item.addEventListener('click',function(){
                notif.read=true;saveNotifications();updateNotificationBadge();renderNotificationList();
                if(notif.docId){
                    var doc=documents.find(function(d){return d.id===notif.docId;});
                    if(doc){
                        if(activeDocId!==doc.id){activeDocId=doc.id;registerVisit(doc);}
                        isEditing=false;isAdminMode=false;activeSearchTerm='';
                        renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();closeNotifPanel();
                    }
                }
            });
            list.appendChild(item);
        });
    }
    function openNotifPanel(){document.getElementById('notifPanel').classList.remove('hidden');renderNotificationList();}
    function closeNotifPanel(){document.getElementById('notifPanel').classList.add('hidden');}

    // RENDERIZADO
    function renderSidebar(){
        var ul=document.getElementById('docListSidebar');ul.innerHTML='';
        if(documents.length===0){ul.innerHTML='<li style="color:#72777d;font-style:italic;">No hay documentos aún</li>';return;}
        documents.forEach(function(doc){
            var li=document.createElement('li');
            li.className=doc.id===activeDocId?'active':'';
            var ownerBadge=(currentUser&&doc.author===currentUser&&currentUser!==ADMIN_USERNAME)?'<span class="doc-owner-badge"><i class="fas fa-crown"></i> mío</span>':'';
            var isNew=(Date.now()-new Date(doc.editedAt).getTime())<86400000;
            var newBadge=isNew?'<span class="doc-new-badge">NUEVO</span>':'';
            li.innerHTML=escapeHtml(doc.title)+' '+ownerBadge+' '+newBadge+'<span class="doc-meta"><i class="fas fa-user-pen"></i> '+escapeHtml(doc.lastEditedBy||doc.author)+'<br><i class="fas fa-clock"></i> '+formatDateTime(doc.editedAt)+'<br><span class="doc-views"><i class="fas fa-eye"></i> '+(doc.visits||0)+' visitas</span></span>';
            li.addEventListener('click',function(){
                if(activeDocId!==doc.id){activeDocId=doc.id;registerVisit(doc);}
                isEditing=false;isAdminMode=false;activeSearchTerm='';
                renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();
            });
            ul.appendChild(li);
        });
    }
    function renderArticle(){
        var container=document.getElementById('articleView');
        var doc=getActiveDoc();
        if(!doc){container.innerHTML='<div class="empty-state"><i class="fas fa-star" style="font-size:2rem;color:#c8ccd1;"></i><p>No hay documento seleccionado. Crea uno nuevo si eres usuario registrado.</p></div>';return;}
        var imagesHtml='';
        if(doc.images&&doc.images.length>0){
            imagesHtml='<div class="article-images">';
            doc.images.forEach(function(img){var size=img.size||120;imagesHtml+='<div class="article-image"><img src="'+img.data+'" alt="Imagen del fenómeno" style="width:'+size+'px;max-width:100%;"></div>';});
            imagesHtml+='</div>';
        }
        var tagsHtml='';
        if(doc.tags&&doc.tags.length>0){
            tagsHtml='<div class="tags-section"><strong>Etiquetas:</strong><br>';
            doc.tags.forEach(function(tag){tagsHtml+='<span class="tag" data-tag="'+escapeHtml(tag)+'"><i class="fas fa-tag"></i>'+escapeHtml(tag)+'</span>';});
            tagsHtml+='</div>';
        }
        var adminTag=doc.lastEditedBy===ADMIN_USERNAME?'<span class="admin-tag">ADMIN</span>':'';
        var ownerTag=(doc.author&&doc.author!==ADMIN_USERNAME)?'<span class="owner-tag"><i class="fas fa-crown"></i> '+escapeHtml(doc.author)+'</span>':'';
        var contentHtml=doc.content?highlightContent(doc.content,activeSearchTerm):'<em>Sin contenido todavía.</em>';
        var ownershipNotice='';
        if(currentUser&&!isAdmin()){
            if(isDocOwner(doc)){ownershipNotice='<div class="ownership-notice"><i class="fas fa-check-circle"></i> Eres el autor de este documento. Puedes editarlo.</div>';}
            else{ownershipNotice='<div class="ownership-notice warning"><i class="fas fa-lock"></i> Solo <strong>'+escapeHtml(doc.author)+'</strong> (autor) puede editar este documento. Puedes leerlo pero no modificarlo.</div>';}
        }else if(!currentUser){ownershipNotice='<div class="ownership-notice warning"><i class="fas fa-lock"></i> Inicia sesión para editar. Solo el autor <strong>'+escapeHtml(doc.author)+'</strong> puede modificar este documento.</div>';}
        else if(isAdmin()){ownershipNotice='<div class="ownership-notice"><i class="fas fa-shield-alt"></i> Modo administrador. Puedes corregir o eliminar cualquier documento.</div>';}
        container.innerHTML='<div class="article-header"><h1 class="article-title">'+escapeHtml(doc.title)+' '+adminTag+' '+ownerTag+'</h1><div class="article-author"><i class="fas fa-user-pen"></i> Última edición por: <strong>'+escapeHtml(doc.lastEditedBy||doc.author||'—')+'</strong>'+(doc.author&&doc.author!==doc.lastEditedBy?' · Autor original: '+escapeHtml(doc.author):'')+'</div><div class="article-datetime"><i class="fas fa-clock"></i> Fecha y hora de edición: <strong>'+formatDateTime(doc.editedAt)+'</strong></div><div class="article-views"><i class="fas fa-eye"></i> <strong>'+(doc.visits||0)+'</strong> visitas'+(activeSearchTerm?' · <i class="fas fa-search" style="color:#3366cc;"></i> Resaltando: "<strong>'+escapeHtml(activeSearchTerm)+'</strong>"':'')+'</div></div>'+ownershipNotice+imagesHtml+'<div class="article-body">'+contentHtml+'</div>'+tagsHtml;
        container.querySelectorAll('.tag').forEach(function(el){
            el.addEventListener('click',function(){
                var tag=el.dataset.tag;
                var found=documents.find(function(d){return (d.tags||[]).includes(tag);});
                if(found){
                    if(activeDocId!==found.id){activeDocId=found.id;registerVisit(found);}
                    isEditing=false;isAdminMode=false;activeSearchTerm='';
                    renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();
                }else{alert('No se encontró otro documento con esa etiqueta.');}
            });
        });
        if(currentUser&&!isAdmin()&&isDocOwner(doc)){
            var header=container.querySelector('.article-header');
            if(header&&!header.querySelector('.edit-btn')){
                var btn=document.createElement('button');
                btn.className='btn-wiki secondary edit-btn';btn.style.marginTop='8px';btn.style.fontSize='13px';
                btn.innerHTML='<i class="fas fa-edit"></i> Editar mi artículo';
                btn.addEventListener('click',function(){isEditing=true;isAdminMode=false;updateEditorVisibility();updateAdminVisibility();document.getElementById('editorPanel').scrollIntoView({behavior:'smooth'});});
                header.appendChild(btn);
            }
        }
        if(isAdmin()){
            var header2=container.querySelector('.article-header');
            if(header2&&!header2.querySelector('.admin-btn')){
                var btn2=document.createElement('button');
                btn2.className='btn-wiki danger admin-btn';btn2.style.marginTop='8px';btn2.style.marginLeft='6px';btn2.style.fontSize='13px';
                btn2.innerHTML='<i class="fas fa-shield-alt"></i> Modo Administrador';
                btn2.addEventListener('click',function(){isAdminMode=true;isEditing=false;updateEditorVisibility();updateAdminVisibility();document.getElementById('adminPanel').scrollIntoView({behavior:'smooth'});});
                header2.appendChild(btn2);
            }
        }
        if(activeSearchTerm){var mark=container.querySelector('.article-body mark');if(mark){setTimeout(function(){mark.scrollIntoView({behavior:'smooth',block:'center'});},150);}}
    }
    function updateEditorVisibility(){
        var editorPanel=document.getElementById('editorPanel');
        var newDocArea=document.getElementById('newDocArea');
        var doc=getActiveDoc();
        if(currentUser&&!isAdmin()&&isEditing&&doc&&isDocOwner(doc)){editorPanel.classList.remove('hidden');newDocArea.classList.remove('hidden');loadEditorData(doc);}
        else{editorPanel.classList.add('hidden');if(currentUser&&!isAdmin()){newDocArea.classList.remove('hidden');}else{newDocArea.classList.add('hidden');}}
    }
    function updateAdminVisibility(){
        var adminPanel=document.getElementById('adminPanel');
        var doc=getActiveDoc();
        if(isAdmin()&&isAdminMode&&doc){adminPanel.classList.remove('hidden');loadAdminData(doc);renderRevisionList(doc.id);}
        else{adminPanel.classList.add('hidden');}
    }
    function loadEditorData(doc){
        if(!doc)return;
        document.getElementById('editTitle').value=doc.title||'';
        document.getElementById('editContent').value=doc.content||'';
        renderEditTags(doc.tags||[]);
        renderImageSlots(doc.images||[]);
        document.getElementById('editMessage').classList.add('hidden');
    }
    function loadAdminData(doc){
        if(!doc)return;
        document.getElementById('adminTitle').value=doc.title||'';
        document.getElementById('adminContent').value=doc.content||'';
        document.getElementById('adminReason').value='';
        document.getElementById('adminMessage').classList.add('hidden');
    }
    function renderRevisionList(docId){
        var ul=document.getElementById('revisionList');
        var revs=revisions[docId]||[];
        ul.innerHTML='';
        if(revs.length===0){ul.innerHTML='<li style="color:#72777d;">Sin revisiones registradas</li>';return;}
        revs.forEach(function(rev,idx){
            var li=document.createElement('li');
            li.innerHTML='<span class="rev-info"><strong>'+escapeHtml(rev.action)+'</strong> por <em>'+escapeHtml(rev.user||'—')+'</em><br><span style="color:#72777d;">'+formatDateTime(rev.timestamp)+(rev.details?' · '+escapeHtml(rev.details):'')+'</span></span><span class="rev-actions"><button class="del" data-doc="'+docId+'" data-idx="'+idx+'">Borrar registro</button></span>';
            li.querySelector('.del').addEventListener('click',function(e){
                e.stopPropagation();
                if(revisions[docId]){revisions[docId].splice(idx,1);saveRevisions();renderRevisionList(docId);}
            });
            ul.appendChild(li);
        });
    }
    function renderEditTags(tags){
        var container=document.getElementById('editTagsContainer');
        container.innerHTML='';
        if(!tags||tags.length===0){container.innerHTML='<span style="color:#72777d;font-size:12px;">Sin etiquetas</span>';return;}
        tags.forEach(function(tag){
            var span=document.createElement('span');
            span.className='tag';
            span.innerHTML='<i class="fas fa-tag"></i>'+escapeHtml(tag)+' <span class="remove-tag" title="Eliminar">&times;</span>';
            span.querySelector('.remove-tag').addEventListener('click',function(e){
                e.stopPropagation();
                var doc=getActiveDoc();if(!doc||!isDocOwner(doc))return;
                doc.tags=doc.tags.filter(function(t){return t!==tag;});
                doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();
                saveDocs();renderEditTags(doc.tags);renderSidebar();renderArticle();
            });
            container.appendChild(span);
        });
    }
    function renderImageSlots(images){
        var container=document.getElementById('imageSlots');
        container.innerHTML='';
        var total=images.length;
        for(var i=0;i<MAX_IMAGES;i++){
            (function(i){
                var img=images[i]||null;
                var slot=document.createElement('div');
                slot.className='image-slot';
                slot.innerHTML='<div class="slot-number">'+(i+1)+'</div><div class="slot-preview">'+(img?'<img src="'+img.data+'" alt="Imagen '+(i+1)+'">':'<i class="fas fa-camera"></i>')+'</div><div class="slot-size-row"><label>Tamaño:</label><select data-idx="'+i+'" class="size-select" '+(img?'':'disabled')+'><option value="80"'+(img&&img.size==80?' selected':'')+'>80px</option><option value="120"'+(img&&img.size==120?' selected':'')+'>120px</option><option value="200"'+(img&&img.size==200?' selected':'')+'>200px</option><option value="300"'+(img&&img.size==300?' selected':'')+'>300px</option></select></div><div class="slot-actions">'+(img?'<button class="del" data-idx="'+i+'">Quitar</button>':'')+'</div>';
                container.appendChild(slot);
                var sel=slot.querySelector('.size-select');
                if(sel&&img){sel.addEventListener('change',function(e){var idx=parseInt(e.target.dataset.idx,10);var doc=getActiveDoc();if(!doc||!isDocOwner(doc)||!doc.images[idx])return;doc.images[idx].size=parseInt(e.target.value,10);doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();saveDocs();renderArticle();renderSidebar();});}
                var delBtn=slot.querySelector('.slot-actions .del');
                if(delBtn){delBtn.addEventListener('click',function(e){var idx=parseInt(e.target.dataset.idx,10);var doc=getActiveDoc();if(!doc||!isDocOwner(doc))return;doc.images.splice(idx,1);doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();saveDocs();renderImageSlots(doc.images);renderArticle();renderSidebar();updateImageUploadState(doc.images.length);});}
            })(i);
        }
        updateImageUploadState(total);
    }
    function updateImageUploadState(count){
        var input=document.getElementById('editImageUpload');
        var msg=document.getElementById('imageLimitMsg');
        msg.textContent=count+'/'+MAX_IMAGES+' imágenes';
        if(count>=MAX_IMAGES){input.disabled=true;msg.style.color='#b02a2a';msg.textContent+=' · Límite alcanzado';}
        else{input.disabled=false;msg.style.color='#72777d';}
    }

    // AUTENTICACIÓN
    function updateAuthUI(){
        var loginForm=document.getElementById('loginTopForm');
        var registerForm=document.getElementById('registerTopForm');
        var loggedInfo=document.getElementById('loggedTopInfo');
        var loggedUsername=document.getElementById('loggedUsername');
        var loggedUserEmail=document.getElementById('loggedUserEmail');
        var adminBadgeTop=document.getElementById('adminBadgeTop');
        var notifBtn=document.getElementById('btnNotifications');
        if(currentUser){
            loginForm.classList.add('hidden');registerForm.classList.add('hidden');loggedInfo.classList.remove('hidden');
            loggedUsername.textContent=currentUser;loggedUserEmail.textContent=getUserEmail(currentUser);
            notifBtn.classList.remove('hidden');
            if(isAdmin())adminBadgeTop.classList.remove('hidden');else adminBadgeTop.classList.add('hidden');
            updateNotificationBadge();
        }else{
            loginForm.classList.remove('hidden');registerForm.classList.add('hidden');loggedInfo.classList.add('hidden');
            adminBadgeTop.classList.add('hidden');notifBtn.classList.add('hidden');closeNotifPanel();
        }
    }
    document.getElementById('btnShowRegister').addEventListener('click',function(){
        document.getElementById('loginTopForm').classList.add('hidden');
        document.getElementById('registerTopForm').classList.remove('hidden');
        document.getElementById('authMessage').classList.add('hidden');
    });
    document.getElementById('btnCancelRegister').addEventListener('click',function(){
        document.getElementById('registerTopForm').classList.add('hidden');
        document.getElementById('loginTopForm').classList.remove('hidden');
        document.getElementById('authMessage').classList.add('hidden');
    });
    document.getElementById('btnRegisterTop').addEventListener('click',function(){
        var user=document.getElementById('registerUser').value.trim();
        var email=document.getElementById('registerEmail').value.trim();
        var pass=document.getElementById('registerPass').value.trim();
        if(!user||!email||!pass){showMessage('authMessage','Usuario, correo y contraseña son obligatorios','error');return;}
        if(!isValidEmail(email)){showMessage('authMessage','Correo electrónico inválido (ej: nombre@dominio.com)','error');return;}
        if(users[user]){showMessage('authMessage','El usuario ya existe','error');return;}
        if(user===ADMIN_USERNAME){showMessage('authMessage','Nombre de usuario reservado','error');return;}
        var emailExists=Object.values(users).some(function(u){return u.email&&u.email.toLowerCase()===email.toLowerCase();});
        if(emailExists){showMessage('authMessage','Ese correo ya está registrado','error');return;}
        users[user]={password:pass,email:email};saveUsers();currentUser=user;saveCurrentUser();
        createNotification(user,'¡Bienvenido/a a Registro Astronómico!','Hola '+user+', tu cuenta ha sido creada con el correo '+email+'. Ya puedes crear y editar tus propios documentos astronómicos.','welcome',null);
        sendEmailNotification(email,'🌌 ¡Bienvenido/a a Registro colectivo e informativo de fenómenos astronómicos!','Hola '+user+',\n\n¡Tu cuenta ha sido creada exitosamente!\n\nUsuario: '+user+'\nCorreo: '+email+'\n\nAhora puedes crear tus propios documentos, editarlos, recibir notificaciones y más.\n\nEquipo Astronómico','welcome');
        document.getElementById('registerUser').value='';document.getElementById('registerEmail').value='';document.getElementById('registerPass').value='';
        updateAuthUI();updateEditorVisibility();updateAdminVisibility();renderSidebar();renderArticle();renderNotificationList();
        showMessage('authMessage','✅ Cuenta creada. Correo de bienvenida enviado a '+email,'success');
    });
    document.getElementById('btnLoginTop').addEventListener('click',function(){
        var user=document.getElementById('loginUser').value.trim();
        var pass=document.getElementById('loginPass').value.trim();
        if(!users[user]||users[user].password!==pass){showMessage('authMessage','Credenciales incorrectas','error');return;}
        currentUser=user;saveCurrentUser();
        document.getElementById('loginUser').value='';document.getElementById('loginPass').value='';
        updateAuthUI();updateEditorVisibility();updateAdminVisibility();renderSidebar();renderArticle();renderNotificationList();
        showMessage('authMessage','Sesión iniciada como '+user,'success');
    });
    document.getElementById('btnLogoutTop').addEventListener('click',function(){
        currentUser=null;saveCurrentUser();isEditing=false;isAdminMode=false;closeNotifPanel();
        updateAuthUI();updateEditorVisibility();updateAdminVisibility();renderSidebar();renderArticle();
        showMessage('authMessage','Sesión cerrada','success');
    });

    // CAMPANA
    document.getElementById('btnNotifications').addEventListener('click',function(e){
        e.stopPropagation();
        var panel=document.getElementById('notifPanel');
        if(panel.classList.contains('hidden'))openNotifPanel();else closeNotifPanel();
    });
    document.getElementById('btnCloseNotif').addEventListener('click',closeNotifPanel);
    document.getElementById('btnMarkAllRead').addEventListener('click',function(){
        if(!currentUser)return;
        var userNotifs=notifications[currentUser]||[];
        userNotifs.forEach(function(n){n.read=true;});
        saveNotifications();updateNotificationBadge();renderNotificationList();
    });
    document.addEventListener('click',function(e){
        var panel=document.getElementById('notifPanel');
        var btn=document.getElementById('btnNotifications');
        if(!panel.classList.contains('hidden')&&!panel.contains(e.target)&&!btn.contains(e.target))closeNotifPanel();
    });

    // EDITOR
    document.getElementById('btnSaveEdit').addEventListener('click',function(){
        if(!currentUser||isAdmin())return;
        var doc=getActiveDoc();if(!doc)return;
        if(!isDocOwner(doc)){showMessage('editMessage','Solo el autor puede editar este documento','error');return;}
        var title=document.getElementById('editTitle').value.trim();
        var content=document.getElementById('editContent').value.trim();
        if(!title){showMessage('editMessage','El título no puede estar vacío','error');return;}
        doc.title=title;doc.content=content;doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();
        saveDocs();addRevision(doc.id,'Edición del autor','Título: '+title);
        isEditing=false;activeSearchTerm='';renderSidebar();renderArticle();updateEditorVisibility();
        showMessage('authMessage','Cambios guardados el '+formatDateTime(doc.editedAt),'success');
    });
    document.getElementById('btnCancelEdit').addEventListener('click',function(){isEditing=false;updateEditorVisibility();renderArticle();});
    document.getElementById('btnAddTag').addEventListener('click',function(){
        if(!currentUser||isAdmin())return;
        var doc=getActiveDoc();if(!doc)return;
        if(!isDocOwner(doc)){showMessage('editMessage','Solo el autor puede añadir etiquetas','error');return;}
        var input=document.getElementById('newTagInput');var tag=input.value.trim();
        if(!tag)return;
        if(!doc.tags)doc.tags=[];
        if(doc.tags.includes(tag)){showMessage('editMessage','La etiqueta ya existe','error');input.value='';return;}
        doc.tags.push(tag);doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();
        saveDocs();renderEditTags(doc.tags);renderSidebar();renderArticle();input.value='';
        showMessage('editMessage','Etiqueta añadida','success');
    });
    document.getElementById('editImageUpload').addEventListener('change',function(e){
        var file=e.target.files[0];
        if(!file||!currentUser||isAdmin()){e.target.value='';return;}
        var doc=getActiveDoc();if(!doc)return;
        if(!isDocOwner(doc)){showMessage('editMessage','Solo el autor puede subir imágenes','error');e.target.value='';return;}
        if(!doc.images)doc.images=[];
        if(doc.images.length>=MAX_IMAGES){showMessage('editMessage','Máximo '+MAX_IMAGES+' imágenes por documento','error');e.target.value='';return;}
        var reader=new FileReader();
        reader.onload=function(ev){
            doc.images.push({data:ev.target.result,size:120});
            doc.lastEditedBy=currentUser;doc.editedAt=new Date().toISOString();
            saveDocs();renderImageSlots(doc.images);renderArticle();renderSidebar();
            showMessage('editMessage','Imagen '+doc.images.length+'/'+MAX_IMAGES+' subida','success');
        };
        reader.readAsDataURL(file);e.target.value='';
    });

    // ADMIN
    document.getElementById('btnAdminSave').addEventListener('click',function(){
        if(!isAdmin())return;
        var doc=getActiveDoc();if(!doc)return;
        var title=document.getElementById('adminTitle').value.trim();
        var content=document.getElementById('adminContent').value.trim();
        var reason=document.getElementById('adminReason').value.trim();
        if(!title){showMessage('adminMessage','El título no puede estar vacío','error');return;}
        if(!reason){showMessage('adminMessage','Indica el motivo de la corrección','error');return;}
        doc.title=title;doc.content=content;doc.lastEditedBy=ADMIN_USERNAME;
        if(!doc.author)doc.author=ADMIN_USERNAME;
        doc.editedAt=new Date().toISOString();
        saveDocs();addRevision(doc.id,'Corrección administrativa',reason);
        notifyUserAboutAdminChange(doc,reason);
        isAdminMode=false;renderSidebar();renderArticle();updateAdminVisibility();
        showMessage('authMessage','Corrección aplicada y autor notificado el '+formatDateTime(doc.editedAt),'success');
    });
    document.getElementById('btnAdminCancel').addEventListener('click',function(){isAdminMode=false;updateAdminVisibility();renderArticle();});
    document.getElementById('btnAdminDelete').addEventListener('click',function(){
        if(!isAdmin())return;
        var doc=getActiveDoc();if(!doc)return;
        if(!confirm('¿Eliminar definitivamente el documento "'+doc.title+'"?'))return;
        if(doc.author&&doc.author!==ADMIN_USERNAME){
            var ownerEmail=getUserEmail(doc.author);
            if(ownerEmail){
                createNotification(doc.author,'Tu documento ha sido eliminado','"'+doc.title+'" fue eliminado por el administrador','admin_correction',null);
                sendEmailNotification(ownerEmail,'🗑️ Tu documento ha sido eliminado','Hola '+doc.author+',\n\nTu documento "'+doc.title+'" ha sido eliminado por el administrador.\n\nSaludos.','admin_correction');
            }
        }
        documents=documents.filter(function(d){return d.id!==doc.id;});
        delete revisions[doc.id];saveDocs();saveRevisions();
        activeDocId=documents.length>0?documents[0].id:null;
        isAdminMode=false;activeSearchTerm='';
        renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();
        showMessage('authMessage','Documento eliminado','success');
    });

    // NUEVO DOCUMENTO
    document.getElementById('btnNewDoc').addEventListener('click',function(){
        if(!currentUser||isAdmin()){showMessage('authMessage','Inicia sesión como usuario para crear documentos','error');return;}
        var newId='doc'+Date.now();
        var newDoc={id:newId,title:'Nuevo fenómeno astronómico',content:'',author:currentUser,lastEditedBy:currentUser,editedAt:new Date().toISOString(),tags:[],images:[],imageSize:120,visits:0};
        documents.push(newDoc);saveDocs();addRevision(newId,'Creación','Documento creado por '+currentUser);
        notifyAllUsersNewPublication(newDoc,currentUser);
        activeDocId=newId;isEditing=true;activeSearchTerm='';
        renderSidebar();renderArticle();updateEditorVisibility();
        document.getElementById('editTitle').focus();document.getElementById('editTitle').select();
        showMessage('authMessage','Documento creado. Se ha notificado a los usuarios registrados.','success');
    });

    // BUSCADOR
    document.getElementById('btnSearch').addEventListener('click',performSearch);
    document.getElementById('btnClearSearch').addEventListener('click',function(){document.getElementById('searchQuery').value='';document.getElementById('searchResults').innerHTML='';});
    document.getElementById('searchQuery').addEventListener('keypress',function(e){if(e.key==='Enter')performSearch();});
    function performSearch(){
        var query=document.getElementById('searchQuery').value.trim().toLowerCase();
        var field=document.getElementById('searchField').value;
        var sort=document.getElementById('searchSort').value;
        var resultsDiv=document.getElementById('searchResults');
        if(!query){resultsDiv.innerHTML='<div class="no-results">Escribe algo para buscar</div>';return;}
        var results=documents.filter(function(doc){
            var title=(doc.title||'').toLowerCase();
            var content=(doc.content||'').toLowerCase();
            var tags=(doc.tags||[]).join(' ').toLowerCase();
            var author=(doc.lastEditedBy||doc.author||'').toLowerCase();
            switch(field){
                case 'title':return title.includes(query);
                case 'content':return content.includes(query);
                case 'tags':return tags.includes(query);
                case 'author':return author.includes(query);
                default:return title.includes(query)||content.includes(query)||tags.includes(query)||author.includes(query);
            }
        });
        if(sort==='title')results.sort(function(a,b){return (a.title||'').localeCompare(b.title||'');});
        else if(sort==='author')results.sort(function(a,b){return (a.lastEditedBy||'').localeCompare(b.lastEditedBy||'');});
        resultsDiv.innerHTML='';
        if(results.length===0){resultsDiv.innerHTML='<div class="no-results">Sin resultados</div>';return;}
        results.forEach(function(doc){
            var div=document.createElement('div');
            div.className='search-result-item';
            var titleHtml=highlightText(doc.title,query);
            var snippet=getSnippet(doc.content,query);
            div.innerHTML='<strong>'+titleHtml+'</strong><span class="views-badge"><i class="fas fa-eye"></i> '+(doc.visits||0)+'</span><span class="sr-meta">'+escapeHtml(doc.lastEditedBy||doc.author||'—')+' · '+formatDateTime(doc.editedAt)+'</span>'+(snippet?'<span class="sr-snippet">'+snippet+'</span>':'');
            div.addEventListener('click',function(){
                if(activeDocId!==doc.id){activeDocId=doc.id;registerVisit(doc);}
                isEditing=false;isAdminMode=false;activeSearchTerm=query;
                renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();
                document.getElementById('searchResults').innerHTML='';document.getElementById('searchQuery').value='';
            });
            resultsDiv.appendChild(div);
        });
    }
    function getSnippet(content,query){
        if(!content||!query)return '';
        var lower=content.toLowerCase();var idx=lower.indexOf(query.toLowerCase());
        if(idx===-1)return '';
        var start=Math.max(0,idx-30);var end=Math.min(content.length,idx+query.length+50);
        var snippet=content.substring(start,end);
        if(start>0)snippet='...'+snippet;
        if(end<content.length)snippet=snippet+'...';
        return highlightText(snippet,query);
    }
    function highlightText(text,query){
        if(!text)return '';
        var escaped=escapeHtml(text);
        if(!query)return escaped;
        var regex=new RegExp('('+query.replace(/[.*+?^${}()|[\]\\]/g,'\\$&')+')','gi');
        return escaped.replace(regex,'<mark style="background:#ffe066;padding:0 1px;">$1</mark>');
    }

    // INICIALIZACIÓN
    function init(){
        if(!users[ADMIN_USERNAME]){users[ADMIN_USERNAME]={password:ADMIN_PASSWORD,email:ADMIN_EMAIL};saveUsers();}
        updateAuthUI();
        var initialDoc=getActiveDoc();
        if(initialDoc)registerVisit(initialDoc);
        renderSidebar();renderArticle();updateEditorVisibility();updateAdminVisibility();
        if(currentUser){renderNotificationList();updateNotificationBadge();}
        if(!localStorage.getItem(STORAGE_USERS))saveUsers();
        if(!localStorage.getItem(STORAGE_DOCS))saveDocs();
        if(!localStorage.getItem(STORAGE_REVISIONS))saveRevisions();
        if(!localStorage.getItem(STORAGE_NOTIFICATIONS))saveNotifications();
        if(!localStorage.getItem(STORAGE_EMAILS_SENT))saveEmailsSent();
        console.log('🔔 Sistema de notificaciones activo.');
        console.log('📧 Envío real de correos:',EMAILJS_ENABLED?'ACTIVADO':'SIMULADO (configura EmailJS para envío real)');
    }
    init();
})();
</script>
</body>
</html>