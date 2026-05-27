<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>المجموعة الكاملة - الأشكال ثلاثية الأبعاد</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(135deg, #0a1a0f, #061208, #0a1a0f);
            min-height: 100vh;
            font-family: 'Amiri', 'Segoe UI', 'Tahoma', system-ui, sans-serif;
            overflow-x: hidden;
        }

        .header {
            text-align: center;
            padding: 30px 20px;
            background: linear-gradient(135deg, rgba(0,0,0,0.5), rgba(212,175,55,0.15));
            backdrop-filter: blur(8px);
            border-bottom: 2px solid #d4af37;
        }

        .header h1 {
            color: #d4af37;
            font-size: 2rem;
            text-shadow: 0 0 15px rgba(212,175,55,0.5);
        }

        .header p {
            color: #e8c468;
            margin-top: 8px;
        }

        .header .count {
            display: inline-block;
            background: rgba(212,175,55,0.2);
            padding: 5px 15px;
            border-radius: 30px;
            margin-top: 12px;
            font-size: 0.9rem;
        }

        /* شبكة المجسمات */
        .shapes-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
            padding: 40px 20px;
            max-width: 1600px;
            margin: 0 auto;
        }

        .shape-card {
            background: rgba(0,0,0,0.3);
            backdrop-filter: blur(5px);
            border-radius: 30px;
            padding: 20px 15px;
            text-align: center;
            border: 1px solid rgba(212,175,55,0.3);
            transition: all 0.3s ease;
        }

        .shape-card:hover {
            border-color: #d4af37;
            box-shadow: 0 0 25px rgba(212,175,55,0.2);
            transform: translateY(-5px);
        }

        .shape-title {
            color: #d4af37;
            font-size: 1.2rem;
            margin-top: 12px;
            margin-bottom: 5px;
        }

        .shape-desc {
            color: #b8a45c;
            font-size: 0.75rem;
            margin-bottom: 10px;
        }

        .scene {
            width: 260px;
            height: 260px;
            margin: 0 auto;
            position: relative;
        }

        /* ========== حركات عامة ========== */
        @keyframes rotateFull {
            0% { transform: rotateX(0deg) rotateY(0deg) rotateZ(0deg); }
            100% { transform: rotateX(360deg) rotateY(360deg) rotateZ(360deg); }
        }

        @keyframes rotateYonly {
            0% { transform: rotateY(0deg); }
            100% { transform: rotateY(360deg); }
        }

        @keyframes rotateXonly {
            0% { transform: rotateX(0deg); }
            100% { transform: rotateX(360deg); }
        }

        @keyframes bounce {
            0%, 100% { transform: translateY(0px) rotateY(0deg); }
            50% { transform: translateY(-20px) rotateY(180deg); }
        }

        @keyframes pulse {
            0% { transform: scale(1) rotateX(0deg); }
            50% { transform: scale(1.05) rotateX(180deg); }
            100% { transform: scale(1) rotateX(360deg); }
        }

        @keyframes float {
            0% { transform: translateY(0px) rotateX(0deg) rotateY(0deg); }
            50% { transform: translateY(-15px) rotateX(180deg) rotateY(180deg); }
            100% { transform: translateY(0px) rotateX(360deg) rotateY(360deg); }
        }

        @keyframes spinFast {
            from { transform: rotateY(0deg); }
            to { transform: rotateY(360deg); }
        }

        @keyframes spinSlow {
            from { transform: rotateX(0deg) rotateY(0deg); }
            to { transform: rotateX(360deg) rotateY(360deg); }
        }

        /* ========== 1. المكعب (Cube) ========== */
        .cube {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateFull 8s infinite linear;
        }
        .cube .face {
            position: absolute;
            width: 160px;
            height: 160px;
            border: 2px solid #d4af37;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1rem;
            background: rgba(30, 50, 35, 0.95);
            color: #e8c468;
        }
        .cube .front  { transform: translateZ(80px); }
        .cube .back   { transform: rotateY(180deg) translateZ(80px); }
        .cube .right  { transform: rotateY(90deg) translateZ(80px); }
        .cube .left   { transform: rotateY(-90deg) translateZ(80px); }
        .cube .top    { transform: rotateX(90deg) translateZ(80px); }
        .cube .bottom { transform: rotateX(-90deg) translateZ(80px); }

        /* ========== 2. الكرة (Sphere) ========== */
        .sphere {
            width: 170px;
            height: 170px;
            position: relative;
            transform-style: preserve-3d;
            margin: 45px auto;
            animation: rotateFull 10s infinite linear;
        }
        .sphere-ring {
            position: absolute;
            width: 100%;
            height: 100%;
            border-radius: 50%;
            border: 2px solid #d4af37;
        }
        .ring-h { transform: rotateX(0deg); }
        .ring-v1 { transform: rotateY(90deg); }
        .ring-v2 { transform: rotateY(45deg); }
        .ring-v3 { transform: rotateY(-45deg); }
        .ring-d1 { transform: rotateX(45deg); }
        .ring-d2 { transform: rotateX(-45deg); }

        /* ========== 3. الأسطوانة (Cylinder) ========== */
        .cylinder {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateYonly 7s infinite linear;
        }
        .cylinder-top {
            position: absolute;
            width: 120px;
            height: 120px;
            background: radial-gradient(circle, #d4af37, #b88a2a);
            border-radius: 50%;
            top: -60px;
            left: 20px;
            transform: translateZ(60px);
            display: flex;
            align-items: center;
            justify-content: center;
            color: #1a3a2a;
        }
        .cylinder-bottom {
            position: absolute;
            width: 120px;
            height: 120px;
            background: radial-gradient(circle, #8a6018, #6a4010);
            border-radius: 50%;
            bottom: -60px;
            left: 20px;
            transform: translateZ(-60px);
        }
        .cylinder-wall {
            position: absolute;
            width: 120px;
            height: 120px;
            left: 20px;
            top: -60px;
            background: repeating-linear-gradient(45deg, #2a3a2a, #2a3a2a 15px, #1a2a1a 15px, #1a2a1a 30px);
            border-radius: 50% / 20%;
            border: 2px solid #d4af37;
        }

        /* ========== 4. الهرم (Pyramid) ========== */
        .pyramid {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateYonly 12s infinite linear;
        }
        .pyramid-face {
            position: absolute;
            width: 0;
            height: 0;
            border-left: 80px solid transparent;
            border-right: 80px solid transparent;
            border-bottom: 138px solid rgba(212, 175, 55, 0.85);
            transform-origin: bottom;
        }
        .pyramid-face:nth-child(1) { transform: rotateY(0deg) translateZ(80px); }
        .pyramid-face:nth-child(2) { transform: rotateY(72deg) translateZ(80px); border-bottom-color: #c9a03d; }
        .pyramid-face:nth-child(3) { transform: rotateY(144deg) translateZ(80px); border-bottom-color: #b88a2a; }
        .pyramid-face:nth-child(4) { transform: rotateY(216deg) translateZ(80px); border-bottom-color: #dbb45c; }
        .pyramid-face:nth-child(5) { transform: rotateY(288deg) translateZ(80px); border-bottom-color: #e8c468; }
        .pyramid-base {
            position: absolute;
            width: 160px;
            height: 160px;
            background: rgba(30, 50, 35, 0.9);
            border: 2px solid #d4af37;
            transform: rotateX(-90deg) translateZ(69px);
        }

        /* ========== 5. المجسم الثماني (Octahedron) ========== */
        .octahedron {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateFull 9s infinite linear;
        }
        .octa-face {
            position: absolute;
            width: 80px;
            height: 80px;
            background: rgba(42, 74, 42, 0.85);
            border: 1px solid #d4af37;
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
        }
        .octa-face:nth-child(1) { transform: translateZ(56px) rotateX(0deg); }
        .octa-face:nth-child(2) { transform: rotateY(180deg) translateZ(56px); }
        .octa-face:nth-child(3) { transform: rotateY(90deg) translateZ(56px) rotateX(90deg); }
        .octa-face:nth-child(4) { transform: rotateY(-90deg) translateZ(56px) rotateX(90deg); }
        .octa-face:nth-child(5) { transform: rotateX(90deg) translateZ(56px); }
        .octa-face:nth-child(6) { transform: rotateX(-90deg) translateZ(56px); }

        /* ========== 6. المجسم العشري (Dodecahedron) ========== */
        .dodecahedron {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateSlow 15s infinite linear;
        }
        .dodeca-face {
            position: absolute;
            width: 65px;
            height: 65px;
            background: rgba(35, 65, 45, 0.9);
            border: 1px solid #d4af37;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #d4af37;
            font-size: 0.9rem;
        }
        .dodeca-face:nth-child(1) { transform: translateZ(80px); }
        .dodeca-face:nth-child(2) { transform: rotateY(180deg) translateZ(80px); }
        .dodeca-face:nth-child(3) { transform: rotateY(90deg) translateZ(80px); }
        .dodeca-face:nth-child(4) { transform: rotateY(-90deg) translateZ(80px); }
        .dodeca-face:nth-child(5) { transform: rotateX(90deg) translateZ(80px); }
        .dodeca-face:nth-child(6) { transform: rotateX(-90deg) translateZ(80px); }
        .dodeca-face:nth-child(7) { transform: rotateY(45deg) translateZ(80px) rotateX(45deg); }
        .dodeca-face:nth-child(8) { transform: rotateY(-45deg) translateZ(80px) rotateX(45deg); }
        .dodeca-face:nth-child(9) { transform: rotateY(45deg) translateZ(80px) rotateX(-45deg); }
        .dodeca-face:nth-child(10) { transform: rotateY(-45deg) translateZ(80px) rotateX(-45deg); }
        .dodeca-face:nth-child(11) { transform: rotateX(45deg) translateZ(80px) rotateY(45deg); }
        .dodeca-face:nth-child(12) { transform: rotateX(-45deg) translateZ(80px) rotateY(45deg); }

        /* ========== 7. النجمة الثلاثية (Star 3D) ========== */
        .star3d {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateFull 8s infinite linear;
        }
        .star-point {
            position: absolute;
            width: 0;
            height: 0;
            border-left: 18px solid transparent;
            border-right: 18px solid transparent;
            border-bottom: 65px solid #d4af37;
            transform-origin: bottom;
        }
        .star-point:nth-child(1) { transform: rotateY(0deg) translateZ(35px) rotateX(35deg); }
        .star-point:nth-child(2) { transform: rotateY(45deg) translateZ(35px) rotateX(35deg); border-bottom-color: #c9a03d; }
        .star-point:nth-child(3) { transform: rotateY(90deg) translateZ(35px) rotateX(35deg); border-bottom-color: #b88a2a; }
        .star-point:nth-child(4) { transform: rotateY(135deg) translateZ(35px) rotateX(35deg); border-bottom-color: #dbb45c; }
        .star-point:nth-child(5) { transform: rotateY(180deg) translateZ(35px) rotateX(35deg); border-bottom-color: #e8c468; }
        .star-point:nth-child(6) { transform: rotateY(225deg) translateZ(35px) rotateX(35deg); border-bottom-color: #f0d080; }
        .star-point:nth-child(7) { transform: rotateY(270deg) translateZ(35px) rotateX(35deg); border-bottom-color: #ffdf90; }
        .star-point:nth-child(8) { transform: rotateY(315deg) translateZ(35px) rotateX(35deg); border-bottom-color: #d4af37; }
        .star-core {
            position: absolute;
            width: 30px;
            height: 30px;
            background: #e8c468;
            border-radius: 50%;
            top: 65px;
            left: 65px;
            box-shadow: 0 0 15px #d4af37;
        }

        /* ========== 8. القبة (Dome) ========== */
        .dome {
            width: 180px;
            height: 180px;
            position: relative;
            margin: 40px auto;
            animation: rotateYonly 14s infinite linear;
            transform-style: preserve-3d;
        }
        .dome-ring {
            position: absolute;
            width: 160px;
            height: 160px;
            border-radius: 50%;
            border: 2px solid #d4af37;
            left: 10px;
            top: 10px;
        }
        .dome-ring:nth-child(1) { transform: translateZ(8px) scale(1); }
        .dome-ring:nth-child(2) { transform: translateZ(16px) scale(0.9); }
        .dome-ring:nth-child(3) { transform: translateZ(24px) scale(0.8); }
        .dome-ring:nth-child(4) { transform: translateZ(32px) scale(0.7); }
        .dome-ring:nth-child(5) { transform: translateZ(40px) scale(0.6); }
        .dome-ring:nth-child(6) { transform: translateZ(48px) scale(0.5); }
        .dome-ring:nth-child(7) { transform: translateZ(56px) scale(0.4); }
        .dome-ring:nth-child(8) { transform: translateZ(64px) scale(0.3); }
        .dome-ring:nth-child(9) { transform: translateZ(72px) scale(0.2); }
        .dome-ring:nth-child(10) { transform: translateZ(80px) scale(0.1); }

        /* ========== 9. المجسم الماسي (Diamond) ========== */
        .diamond {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateYonly 9s infinite linear;
        }
        .diamond-face {
            position: absolute;
            width: 80px;
            height: 80px;
            background: linear-gradient(135deg, #2a5a3a, #1a3a2a);
            border: 1px solid #d4af37;
        }
        .diamond-face:nth-child(1) { transform: translateZ(40px) rotateX(45deg); background: #d4af37; }
        .diamond-face:nth-child(2) { transform: rotateY(180deg) translateZ(40px) rotateX(45deg); }
        .diamond-face:nth-child(3) { transform: rotateY(90deg) translateZ(40px) rotateX(45deg); }
        .diamond-face:nth-child(4) { transform: rotateY(-90deg) translateZ(40px) rotateX(45deg); }
        .diamond-face:nth-child(5) { transform: rotateX(90deg) translateZ(40px); background: #b88a2a; }
        .diamond-face:nth-child(6) { transform: rotateX(-90deg) translateZ(40px); background: #c9a03d; }

        /* ========== 10. الطارة (Torus) ========== */
        .torus {
            width: 170px;
            height: 170px;
            position: relative;
            transform-style: preserve-3d;
            margin: 45px auto;
            animation: rotateYonly 11s infinite linear;
        }
        .torus-ring {
            position: absolute;
            width: 140px;
            height: 140px;
            border-radius: 50%;
            border: 12px solid rgba(212, 175, 55, 0.7);
            left: 15px;
            top: 15px;
        }
        .torus-ring:nth-child(1) { transform: rotateY(0deg); }
        .torus-ring:nth-child(2) { transform: rotateY(30deg); }
        .torus-ring:nth-child(3) { transform: rotateY(60deg); }
        .torus-ring:nth-child(4) { transform: rotateY(90deg); }
        .torus-ring:nth-child(5) { transform: rotateY(120deg); }
        .torus-ring:nth-child(6) { transform: rotateY(150deg); }

        /* ========== 11. المكعب المشطوف (Beveled Cube) ========== */
        .bevel-cube {
            width: 150px;
            height: 150px;
            position: relative;
            transform-style: preserve-3d;
            margin: 55px auto;
            animation: rotateFull 7s infinite linear;
        }
        .bevel-face {
            position: absolute;
            width: 120px;
            height: 120px;
            background: rgba(30, 50, 35, 0.95);
            border: 2px solid #d4af37;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #e8c468;
            font-size: 0.9rem;
        }
        .bevel-face:nth-child(1) { transform: translateZ(60px); }
        .bevel-face:nth-child(2) { transform: rotateY(180deg) translateZ(60px); }
        .bevel-face:nth-child(3) { transform: rotateY(90deg) translateZ(60px); }
        .bevel-face:nth-child(4) { transform: rotateY(-90deg) translateZ(60px); }
        .bevel-face:nth-child(5) { transform: rotateX(90deg) translateZ(60px); }
        .bevel-face:nth-child(6) { transform: rotateX(-90deg) translateZ(60px); }

        /* ========== 12. المنشور الثلاثي (Triangular Prism) ========== */
        .tri-prism {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateYonly 10s infinite linear;
        }
        .prism-face {
            position: absolute;
            background: rgba(35, 65, 45, 0.9);
            border: 1px solid #d4af37;
        }
        .prism-face:nth-child(1) {
            width: 140px;
            height: 120px;
            transform: translateZ(60px);
        }
        .prism-face:nth-child(2) {
            width: 140px;
            height: 120px;
            transform: rotateY(180deg) translateZ(60px);
        }
        .prism-face:nth-child(3) {
            width: 140px;
            height: 120px;
            transform: rotateY(90deg) translateZ(60px);
        }
        .prism-face:nth-child(4) {
            width: 140px;
            height: 120px;
            transform: rotateY(-90deg) translateZ(60px);
        }
        .prism-face:nth-child(5) {
            width: 160px;
            height: 120px;
            transform: rotateX(90deg) translateZ(60px);
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
        }
        .prism-face:nth-child(6) {
            width: 160px;
            height: 120px;
            transform: rotateX(-90deg) translateZ(60px);
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
        }

        /* ========== 13. الهلال (Crescent 3D) ========== */
        .crescent {
            width: 160px;
            height: 160px;
            position: relative;
            margin: 50px auto;
            animation: rotateYonly 12s infinite linear;
            transform-style: preserve-3d;
        }
        .moon-body {
            position: absolute;
            width: 100px;
            height: 100px;
            background: #e8c468;
            border-radius: 50%;
            left: 30px;
            top: 30px;
            box-shadow: 0 0 20px #d4af37;
            transform: translateZ(40px);
        }
        .moon-shadow {
            position: absolute;
            width: 80px;
            height: 80px;
            background: #1a3a2a;
            border-radius: 50%;
            left: 55px;
            top: 25px;
            transform: translateZ(41px);
        }
        .star-small {
            position: absolute;
            width: 15px;
            height: 15px;
            background: #d4af37;
            border-radius: 50%;
            left: 120px;
            top: 20px;
            transform: translateZ(40px);
            box-shadow: 0 0 10px #d4af37;
        }

        /* ========== 14. البلورة (Crystal) ========== */
        .crystal {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateFull 13s infinite linear;
        }
        .crystal-face {
            position: absolute;
            width: 0;
            height: 0;
            border-left: 60px solid transparent;
            border-right: 60px solid transparent;
            border-bottom: 100px solid rgba(100, 180, 140, 0.6);
            transform-origin: bottom;
        }
        .crystal-face:nth-child(1) { transform: rotateY(0deg) translateZ(45px); border-bottom-color: rgba(100, 200, 150, 0.6); }
        .crystal-face:nth-child(2) { transform: rotateY(60deg) translateZ(45px); border-bottom-color: rgba(80, 180, 130, 0.6); }
        .crystal-face:nth-child(3) { transform: rotateY(120deg) translateZ(45px); border-bottom-color: rgba(100, 190, 140, 0.6); }
        .crystal-face:nth-child(4) { transform: rotateY(180deg) translateZ(45px); border-bottom-color: rgba(120, 210, 160, 0.6); }
        .crystal-face:nth-child(5) { transform: rotateY(240deg) translateZ(45px); border-bottom-color: rgba(90, 185, 135, 0.6); }
        .crystal-face:nth-child(6) { transform: rotateY(300deg) translateZ(45px); border-bottom-color: rgba(110, 195, 145, 0.6); }

        /* ========== 15. البيضة (Ellipsoid) ========== */
        .ellipsoid {
            width: 160px;
            height: 160px;
            position: relative;
            margin: 50px auto;
            animation: bounce 6s ease-in-out infinite;
            transform-style: preserve-3d;
        }
        .egg-shape {
            position: absolute;
            width: 100px;
            height: 130px;
            background: radial-gradient(ellipse at 35% 35%, #d4af37, #b88a2a);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            left: 30px;
            top: 15px;
            transform: translateZ(40px);
            box-shadow: 0 0 20px rgba(212,175,55,0.5);
        }

        /* ========== 16. المنشور السداسي (Hexagonal Prism) ========== */
        .hex-prism {
            width: 160px;
            height: 160px;
            position: relative;
            transform-style: preserve-3d;
            margin: 50px auto;
            animation: rotateYonly 11s infinite linear;
        }
        .hex-side {
            position: absolute;
            width: 60px;
            height: 100px;
            background: rgba(35, 65, 45, 0.9);
            border: 1px solid #d4af37;
            transform-origin: center;
        }
        .hex-side:nth-child(1) { transform: rotateY(0deg) translateZ(60px); }
        .hex-side:nth-child(2) { transform: rotateY(60deg) translateZ(60px); }
        .hex-side:nth-child(3) { transform: rotateY(120deg) translateZ(60px); }
        .hex-side:nth-child(4) { transform: rotateY(180deg) translateZ(60px); }
        .hex-side:nth-child(5) { transform: rotateY(240deg) translateZ(60px); }
        .hex-side:nth-child(6) { transform: rotateY(300deg) translateZ(60px); }
        .hex-top {
            position: absolute;
            width: 120px;
            height: 104px;
            background: rgba(42, 74, 42, 0.9);
            border: 1px solid #d4af37;
            top: -50px;
            left: 20px;
            transform: rotateX(90deg) translateZ(50px);
            clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
        }
        .hex-bottom {
            position: absolute;
            width: 120px;
            height: 104px;
            background: rgba(30, 50, 35, 0.9);
            border: 1px solid #d4af37;
            bottom: -50px;
            left: 20px;
            transform: rotateX(-90deg) translateZ(50px);
            clip-path: polygon(25% 0%, 75% 0%, 100% 50%, 75% 100%, 25% 100%, 0% 50%);
        }

        /* ========== 17. المكعب الدائري (Rounded Cube) ========== */
        .rounded-cube {
            width: 150px;
            height: 150px;
            position: relative;
            transform-style: preserve-3d;
            margin: 55px auto;
            animation: rotateFull 9s infinite linear;
        }
        .round-face {
            position: absolute;
            width: 130px;
            height: 130px;
            background: rgba(30, 50, 35, 0.95);
            border: 2px solid #d4af37;
            border-radius: 25px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: #e8c468;
            font-size: 0.9rem;
        }
        .round-face:nth-child(1) { transform: translateZ(65px); }
        .round-face:nth-child(2) { transform: rotateY(180deg) translateZ(65px); }
        .round-face:nth-child(3) { transform: rotateY(90deg) translateZ(65px); }
        .round-face:nth-child(4) { transform: rotateY(-90deg) translateZ(65px); }
        .round-face:nth-child(5) { transform: rotateX(90deg) translateZ(65px); }
        .round-face:nth-child(6) { transform: rotateX(-90deg) translateZ(65px); }

        /* ========== 18. القلب (Heart 3D) ========== */
        .heart3d {
            width: 160px;
            height: 160px;
            position: relative;
            margin: 50px auto;
            animation: pulse 8s ease-in-out infinite;
            transform-style: preserve-3d;
        }
        .heart-shape {
            position: absolute;
            width: 100px;
            height: 90px;
            background: #d4af37;
            transform: rotate(-45deg) translateZ(40px);
            left: 30px;
            top: 35px;
            box-shadow: 0 0 20px rgba(212,175,55,0.6);
        }
        .heart-shape::before,
        .heart-shape::after {
            content: "";
            position: absolute;
            width: 50px;
            height: 80px;
            background: #d4af37;
            border-radius: 50px 50px 0 0;
        }
        .heart-shape::before {
            left: 50px;
            top: -40px;
            transform: rotate(45deg);
        }
        .heart-shape::after {
            left: -40px;
            top: 0px;
            transform: rotate(45deg);
        }

        /* ========== أزرار التحكم ========== */
        .global-controls {
            display: flex;
            justify-content: center;
            gap: 12px;
            flex-wrap: wrap;
            padding: 20px;
            margin: 20px auto;
            max-width: 700px;
        }
        .global-controls button {
            background: linear-gradient(135deg, #d4af37, #b88a2a);
            border: none;
            padding: 8px 20px;
            border-radius: 40px;
            font-weight: bold;
            cursor: pointer;
            transition: all 0.2s;
            color: #1a3a2a;
        }
        .global-controls button:hover {
            transform: scale(1.05);
            background: #e8c468;
            box-shadow: 0 0 15px rgba(212,175,55,0.5);
        }
        .footer {
            text-align: center;
            padding: 25px;
            color: #b8a45c;
            border-top: 1px solid rgba(212,175,55,0.3);
            margin-top: 20px;
        }
        @keyframes rotateSlow {
            0% { transform: rotateX(0deg) rotateY(0deg); }
            100% { transform: rotateX(360deg) rotateY(360deg); }
        }
    </style>
</head>
<body>
    <div class="header">
        <h1>🕋 المجموعة الكاملة للأشكال ثلاثية الأبعاد 🕋</h1>
        <p>18 شكلاً مختلفاً - حركات متنوعة - تصميم إسلامي أنيق</p>
        <div class="count">✨ 18 شكلاً ثلاثي الأبعاد ✨</div>
    </div>

    <div class="global-controls">
        <button onclick="playAll()">▶ تشغيل الكل</button>
        <button onclick="pauseAll()">⏸ إيقاف الكل</button>
        <button onclick="resetAll()">🔄 إعادة ضبط</button>
    </div>

    <div class="shapes-grid">
        <!-- 1 -->
        <div class="shape-card"><div class="scene"><div class="cube" id="s1"><div class="face front">لا إله إلا الله</div><div class="face back">محمد رسول الله</div><div class="face right">سبحان الله</div><div class="face left">الحمد لله</div><div class="face top">الله أكبر</div><div class="face bottom">🕋</div></div></div><div class="shape-title">📦 المكعب</div><div class="shape-desc">6 وجوه - أساس المجسمات</div></div>

        <!-- 2 -->
        <div class="shape-card"><div class="scene"><div class="sphere" id="s2"><div class="sphere-ring ring-h"></div><div class="sphere-ring ring-v1"></div><div class="sphere-ring ring-v2"></div><div class="sphere-ring ring-v3"></div><div class="sphere-ring ring-d1"></div><div class="sphere-ring ring-d2"></div></div></div><div class="shape-title">⚪ الكرة</div><div class="shape-desc">متناظرة تماماً - رمز الكمال</div></div>

        <!-- 3 -->
        <div class="shape-card"><div class="scene"><div class="cylinder" id="s3"><div class="cylinder-top">ﷺ</div><div class="cylinder-bottom"></div><div class="cylinder-wall"></div></div></div><div class="shape-title">🧴 الأسطوانة</div><div class="shape-desc">قاعدتان دائريتان - جدار منحني</div></div>

        <!-- 4 -->
        <div class="shape-card"><div class="scene"><div class="pyramid" id="s4"><div class="pyramid-face"></div><div class="pyramid-face"></div><div class="pyramid-face"></div><div class="pyramid-face"></div><div class="pyramid-face"></div><div class="pyramid-base"></div></div></div><div class="shape-title">🔺 الهرم</div><div class="shape-desc">قاعدة مربعة - 5 وجوه</div></div>

        <!-- 5 -->
        <div class="shape-card"><div class="scene"><div class="octahedron" id="s5"><div class="octa-face"></div><div class="octa-face"></div><div class="octa-face"></div><div class="octa-face"></div><div class="octa-face"></div><div class="octa-face"></div></div></div><div class="shape-title">💎 المجسم الثماني</div><div class="shape-desc">8 وجوه مثلثة - شكل الماس</div></div>

        <!-- 6 -->
        <div class="shape-card"><div class="scene"><div class="dodecahedron" id="s6"><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div><div class="dodeca-face">ﷺ</div></div></div><div class="shape-title">⭐ المجسم العشري</div><div class="shape-desc">12 وجهاً - معقد وجميل</div></div>

        <!-- 7 -->
        <div class="shape-card"><div class="scene"><div class="star3d" id="s7"><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-point"></div><div class="star-core"></div></div></div><div class="shape-title">🌟 النجمة الثلاثية</div><div class="shape-desc">8 نقاط - رمز النور</div></div>

        <!-- 8 -->
        <div class="shape-card"><div class="scene"><div class="dome" id="s8"><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div><div class="dome-ring"></div></div></div><div class="shape-title">🕌 القبة</div><div class="shape-desc">تشبه قباب المساجد</div></div>

        <!-- 9 -->
        <div class="shape-card"><div class="scene"><div class="diamond" id="s9"><div class="diamond-face"></div><div class="diamond-face"></div><div class="diamond-face"></div><div class="diamond-face"></div><div class="diamond-face"></div><div class="diamond-face"></div></div></div><div class="shape-title">💠 المجسم الماسي</div><div class="shape-desc">6 وجوه - بريق وجمال</div></div>

        <!-- 10 -->
        <div class="shape-card"><div class="scene"><div class="torus" id="s10"><div class="torus-ring"></div><div class="torus-ring"></div><div class="torus-ring"></div><div class="torus-ring"></div><div class="torus-ring"></div><div class="torus-ring"></div></div></div><div class="shape-title">⭕ الطارة</div><div class="shape-desc">حلقة دائرية - رمز الاستمرارية</div></div>

        <!-- 11 -->
        <div class="shape-card"><div class="scene"><div class="bevel-cube" id="s11"><div class="bevel-face">بسم الله</div><div class="bevel-face">الرحمن</div><div class="bevel-face">الرحيم</div><div class="bevel-face">الحمد لله</div><div class="bevel-face">رب العالمين</div><div class="bevel-face">🕋</div></div></div><div class="shape-title">📦 المكعب المشطوف</div><div class="shape-desc">زوايا ناعمة ومستديرة</div></div>

        <!-- 12 -->
        <div class="shape-card"><div class="scene"><div class="tri-prism" id="s12"><div class="prism-face"></div><div class="prism-face"></div><div class="prism-face"></div><div class="prism-face"></div><div class="prism-face"></div><div class="prism-face"></div></div></div><div class="shape-title">📐 المنشور الثلاثي</div><div class="shape-desc">قاعدة مثلثة الشكل</div></div>

        <!-- 13 -->
        <div class="shape-card"><div class="scene"><div class="crescent" id="s13"><div class="moon-body"></div><div class="moon-shadow"></div><div class="star-small"></div></div></div><div class="shape-title">🌙 الهلال</div><div class="shape-desc">رمز إسلامي جميل</div></div>

        <!-- 14 -->
        <div class="shape-card"><div class="scene"><div class="crystal" id="s14"><div class="crystal-face"></div><div class="crystal-face"></div><div class="crystal-face"></div><div class="crystal-face"></div><div class="crystal-face"></div><div class="crystal-face"></div></div></div><div class="shape-title">🔮 البلورة</div><div class="shape-desc">شفافة كالبلور</div></div>

        <!-- 15 -->
        <div class="shape-card"><div class="scene"><div class="ellipsoid" id="s15"><div class="egg-shape"></div></div></div><div class="shape-title">🥚 البيضة</div><div class="shape-desc">شكل بيضاوي ناعم</div></div>

        <!-- 16 -->
        <div class="shape-card"><div class="scene"><div class="hex-prism" id="s16"><div class="hex-side"></div><div class="hex-side"></div><div class="hex-side"></div><div class="hex-side"></div><div class="hex-side"></div><div class="hex-side"></div><div class="hex-top"></div><div class="hex-bottom"></div></div></div><div class="shape-title">🔷 المنشور السداسي</div><div class="shape-desc">6 أوجه جانبية - قاعدة مسدسة</div></div>

        <!-- 17 -->
        <div class="shape-card"><div class="scene"><div class="rounded-cube" id="s17"><div class="round-face">لا إله إلا الله</div><div class="round-face">محمد رسول الله</div><div class="round-face">سبحان الله</div><div class="round-face">الحمد لله</div><div class="round-face">الله أكبر</div><div class="round-face">🕋</div></div></div><div class="shape-title">🟩 المكعب المدور</div><div class="shape-desc">حواف مستديرة ناعمة</div></div>

        <!-- 18 -->
        <div class="shape-card"><div class="scene"><div class="heart3d" id="s18"><div class="heart-shape"></div></div></div><div class="shape-title">❤️ القلب</div><div class="shape-desc">رمز الحب والرحمة</div></div>
    </div>

    <div class="footer">
        <p>✨ مرر الماوس فوق أي مجسم لتوقيفه مؤقتاً | جميع المجسمات تدور بحركات مختلفة ✨</p>
        <p>اللهم صل على محمد وعلى آل محمد</p>
    </div>

    <script>
        const shapes = ['s1','s2','s3','s4','s5','s6','s7','s8','s9','s10','s11','s12','s13','s14','s15','s16','s17','s18'].map(id => document.getElementById(id));
        
        function playAll() { shapes.forEach(s => { if(s) s.style.animationPlayState = 'running'; }); }
        function pauseAll() { shapes.forEach(s => { if(s) s.style.animationPlayState = 'paused'; }); }
        function resetAll() { shapes.forEach(s => { if(s) { s.style.animationPlayState = 'running'; } }); }
        shapes.forEach(s => { if(s) { s.addEventListener('mouseenter', () => s.style.animationPlayState = 'paused'); s.addEventListener('mouseleave', () => s.style.animationPlayState = 'running'); } });
    </script>
</body>
</html>