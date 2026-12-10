<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lab Maya IPA SMP: Eksplorasi Hukum Ohm</title>
    <!-- Google Fonts: Plus Jakarta Sans -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:ital,wght@0,400;0,500;0,600;0,700;0,800;1,400&display=swap" rel="stylesheet">
    
    <style>
        /* ==========================================================================
           1. DESIGN TOKENS & CSS VARIABLES
           ========================================================================== */
        :root {
            /* Palette Utama - Tema Sains & Listrik Modern */
            --primary: #2563EB;         /* Biru Sains */
            --primary-dark: #1D4ED8;
            --primary-light: #EFF6FF;
            --primary-border: #BFDBFE;

            --accent: #F59E0B;          /* Kuning Listrik / Energi */
            --accent-dark: #D97706;
            --accent-light: #FFFBEB;

            --success: #10B981;         /* Hijau Valid / Benar */
            --success-light: #ECFDF5;
            --danger: #EF4444;          /* Merah Peringatan / Salah */
            --danger-light: #FEF2F2;

            /* Netral & Permukaan */
            --bg-body: #F8FAFC;
            --bg-card: #FFFFFF;
            --bg-subtle: #F1F5F9;
            --text-main: #0F172A;
            --text-muted: #475569;
            --text-light: #64748B;
            --border-color: #E2E8F0;

            /* Tipografi & Spasi */
            --font-sans: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;
            --radius-sm: 8px;
            --radius-md: 14px;
            --radius-lg: 20px;
            --shadow-sm: 0 1px 3px rgba(15, 23, 42, 0.05), 0 1px 2px rgba(15, 23, 42, 0.03);
            --shadow-md: 0 10px 25px -5px rgba(15, 23, 42, 0.06), 0 8px 10px -6px rgba(15, 23, 42, 0.03);
            --transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }

        /* ==========================================================================
           2. RESET & BASE STYLES
           ========================================================================== */
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        html {
            scroll-behavior: smooth;
        }

        body {
            font-family: var(--font-sans);
            background-color: var(--bg-body);
            color: var(--text-main);
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
            overflow-x: hidden;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* ==========================================================================
           3. NAVBAR & HERO SECTION
           ========================================================================== */
        .navbar {
            background-color: rgba(255, 255, 255, 0.92);
            backdrop-filter: blur(10px);
            border-bottom: 1px solid var(--border-color);
            position: sticky;
            top: 0;
            z-index: 100;
        }

        .navbar-inner {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 70px;
        }

        .brand {
            display: flex;
            align-items: center;
            gap: 12px;
            text-decoration: none;
            color: var(--text-main);
            font-weight: 800;
            font-size: 1.15rem;
        }

        .brand-icon {
            width: 40px;
            height: 40px;
            background: linear-gradient(135deg, var(--primary), #3B82F6);
            color: white;
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 4px 10px rgba(37, 99, 235, 0.25);
        }

        .nav-links {
            display: flex;
            gap: 8px;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--text-muted);
            font-weight: 600;
            font-size: 0.9rem;
            padding: 8px 14px;
            border-radius: var(--radius-sm);
            transition: var(--transition);
        }

        .nav-links a:hover {
            background-color: var(--primary-light);
            color: var(--primary);
        }

        /* Hero Banner */
        .hero {
            background: linear-gradient(135deg, #1E3A8A 0%, #2563EB 60%, #3B82F6 100%);
            color: white;
            padding: 56px 0 64px;
            position: relative;
            overflow: hidden;
        }

        .hero::after {
            content: "";
            position: absolute;
            right: -80px;
            top: -80px;
            width: 360px;
            height: 360px;
            background: radial-gradient(circle, rgba(245, 158, 11, 0.25) 0%, transparent 70%);
            border-radius: 50%;
            pointer-events: none;
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.3fr 0.7fr;
            gap: 32px;
            align-items: center;
        }

        .badge-kurikulum {
            display: inline-flex;
            align-items: center;
            gap: 6px;
            background-color: rgba(255, 255, 255, 0.16);
            border: 1px solid rgba(255, 255, 255, 0.25);
            padding: 6px 14px;
            border-radius: 999px;
            font-size: 0.82rem;
            font-weight: 600;
            margin-bottom: 16px;
            letter-spacing: 0.02em;
        }

        .hero h1 {
            font-size: clamp(1.85rem, 3.5vw, 2.75rem);
            font-weight: 800;
            line-height: 1.2;
            margin-bottom: 16px;
        }

        .hero p {
            font-size: 1.05rem;
            color: rgba(255, 255, 255, 0.9);
            max-width: 620px;
            margin-bottom: 24px;
        }

        .hero-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
        }

        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 8px;
            padding: 12px 22px;
            border-radius: var(--radius-sm);
            font-family: inherit;
            font-weight: 700;
            font-size: 0.95rem;
            cursor: pointer;
            border: none;
            text-decoration: none;
            transition: var(--transition);
        }

        .btn-accent {
            background-color: var(--accent);
            color: #1E293B;
            box-shadow: 0 4px 14px rgba(245, 158, 11, 0.35);
        }

        .btn-accent:hover {
            background-color: #FBBF24;
            transform: translateY(-2px);
        }

        .btn-outline-white {
            background-color: rgba(255, 255, 255, 0.12);
            color: white;
            border: 1px solid rgba(255, 255, 255, 0.35);
        }

        .btn-outline-white:hover {
            background-color: rgba(255, 255, 255, 0.22);
        }

        .btn-primary {
            background-color: var(--primary);
            color: white;
        }

        .btn-primary:hover {
            background-color: var(--primary-dark);
        }

        .btn-secondary {
            background-color: var(--bg-subtle);
            color: var(--text-main);
            border: 1px solid var(--border-color);
        }

        .btn-secondary:hover {
            background-color: #E2E8F0;
        }

        /* Kartu Rumus Segitiga di Hero */
        .formula-hero-card {
            background: rgba(255, 255, 255, 0.12);
            backdrop-filter: blur(12px);
            border: 1px solid rgba(255, 255, 255, 0.25);
            border-radius: var(--radius-lg);
            padding: 24px;
            text-align: center;
        }

        .formula-hero-card h3 {
            font-size: 0.9rem;
            text-transform: uppercase;
            letter-spacing: 0.08em;
            color: #FDE68A;
            margin-bottom: 12px;
        }

        /* ==========================================================================
           4. SECTION & CARDS GENERAL
           ========================================================================== */
        section {
            padding: 56px 0;
        }

        .section-header {
            margin-bottom: 32px;
        }

        .section-tag {
            display: inline-block;
            color: var(--primary);
            background-color: var(--primary-light);
            font-weight: 700;
            font-size: 0.8rem;
            text-transform: uppercase;
            letter-spacing: 0.06em;
            padding: 5px 12px;
            border-radius: 999px;
            margin-bottom: 10px;
        }

        .section-title {
            font-size: clamp(1.5rem, 2.5vw, 2rem);
            font-weight: 800;
            color: var(--text-main);
            margin-bottom: 8px;
        }

        .section-subtitle {
            color: var(--text-muted);
            font-size: 1rem;
            max-width: 720px;
        }

        .card {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-lg);
            padding: 28px;
            box-shadow: var(--shadow-sm);
        }

        /* ==========================================================================
           5. MATERI RINGKAS HUKUM OHM
           ========================================================================== */
        .concept-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 20px;
            margin-top: 24px;
        }

        .concept-item {
            background-color: var(--bg-card);
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 22px;
            transition: var(--transition);
        }

        .concept-item:hover {
            border-color: var(--primary-border);
            box-shadow: var(--shadow-md);
            transform: translateY(-3px);
        }

        .symbol-badge {
            width: 48px;
            height: 48px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 1.35rem;
            margin-bottom: 14px;
        }

        .symbol-v { background: #FEF3C7; color: #B45309; }
        .symbol-i { background: #DBEAFE; color: #1D4ED8; }
        .symbol-r { background: #FCE7F3; color: #BE185D; }

        .concept-item h3 {
            font-size: 1.1rem;
            font-weight: 700;
            margin-bottom: 6px;
        }

        .concept-item p {
            font-size: 0.92rem;
            color: var(--text-muted);
        }

        .formula-pill {
            display: inline-block;
            margin-top: 12px;
            padding: 4px 10px;
            background: var(--bg-subtle);
            border-radius: 6px;
            font-weight: 700;
            font-size: 0.85rem;
            color: var(--text-main);
        }

        /* ==========================================================================
           6. LABORATORIUM MAYA (SIMULASI & KONTROL)
           ========================================================================== */
        .lab-grid {
            display: grid;
            grid-template-columns: 1.15fr 0.85fr;
            gap: 24px;
            align-items: start;
        }

        /* Visualisasi Rangkaian SVG */
        .circuit-box {
            background: linear-gradient(180deg, #0F172A 0%, #1E293B 100%);
            border-radius: var(--radius-lg);
            padding: 20px;
            color: white;
            position: relative;
            border: 1px solid #334155;
            box-shadow: var(--shadow-md);
        }

        .circuit-toolbar {
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 12px;
            margin-bottom: 14px;
            padding-bottom: 12px;
            border-bottom: 1px solid rgba(255, 255, 255, 0.12);
        }

        .circuit-status {
            display: flex;
            align-items: center;
            gap: 8px;
            font-size: 0.85rem;
            font-weight: 600;
        }

        .status-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
            background-color: var(--success);
            box-shadow: 0 0 8px var(--success);
        }

        .status-dot.off {
            background-color: #64748B;
            box-shadow: none;
        }

        .switch-btn {
            background-color: #334155;
            color: white;
            border: 1px solid #475569;
            padding: 7px 14px;
            border-radius: 8px;
            font-family: inherit;
            font-size: 0.85rem;
            font-weight: 600;
            cursor: pointer;
            display: inline-flex;
            align-items: center;
            gap: 6px;
            transition: var(--transition);
        }

        .switch-btn:hover {
            background-color: #475569;
        }

        .switch-btn.active {
            background-color: var(--success);
            border-color: var(--success);
            color: #064E3B;
        }

        .svg-wrapper {
            width: 100%;
            background-color: rgba(15, 23, 42, 0.6);
            border-radius: 12px;
            padding: 10px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }

        svg#circuitSvg {
            width: 100%;
            height: auto;
            display: block;
        }

        .circuit-legend {
            display: flex;
            flex-wrap: wrap;
            gap: 16px;
            margin-top: 14px;
            font-size: 0.8rem;
            color: #CBD5E1;
        }

        .legend-item {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        .legend-dot {
            width: 10px;
            height: 10px;
            border-radius: 50%;
        }

        /* Panel Kontrol Input */
        .control-group {
            margin-bottom: 24px;
            padding-bottom: 20px;
            border-bottom: 1px solid var(--border-color);
        }

        .control-group:last-of-type {
            border-bottom: none;
            margin-bottom: 16px;
            padding-bottom: 0;
        }

        .control-header {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 10px;
        }

        .control-label {
            font-weight: 700;
            font-size: 0.95rem;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .input-unit-box {
            display: flex;
            align-items: center;
            background: var(--bg-subtle);
            border: 2px solid var(--border-color);
            border-radius: 10px;
            padding: 4px 10px;
            transition: var(--transition);
        }

        .input-unit-box:focus-within {
            border-color: var(--primary);
            background: white;
        }

        .input-unit-box.error {
            border-color: var(--danger);
            background: var(--danger-light);
        }

        .input-unit-box input[type="number"] {
            width: 76px;
            border: none;
            background: transparent;
            font-family: inherit;
            font-weight: 800;
            font-size: 1rem;
            color: var(--text-main);
            text-align: right;
            outline: none;
        }

        .unit-tag {
            font-weight: 700;
            font-size: 0.85rem;
            color: var(--text-muted);
            margin-left: 6px;
        }

        /* Custom Range Slider */
        input[type="range"] {
            -webkit-appearance: none;
            width: 100%;
            height: 8px;
            background: #E2E8F0;
            border-radius: 999px;
            outline: none;
            margin: 10px 0 6px;
        }

        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 22px;
            height: 22px;
            border-radius: 50%;
            background: var(--primary);
            cursor: pointer;
            border: 3px solid white;
            box-shadow: 0 2px 6px rgba(37, 99, 235, 0.4);
            transition: transform 0.15s ease;
        }

        input[type="range"]::-webkit-slider-thumb:hover {
            transform: scale(1.15);
        }

        .range-ticks {
            display: flex;
            justify-content: space-between;
            font-size: 0.78rem;
            color: var(--text-light);
            font-weight: 600;
        }

        /* Pesan Validasi Error */
        .validation-alert {
            display: none;
            background-color: var(--danger-light);
            border: 1px solid #FECACA;
            color: #991B1B;
            padding: 12px 14px;
            border-radius: 10px;
            font-size: 0.86rem;
            margin-top: 10px;
            line-height: 1.45;
        }

        .validation-alert.show {
            display: flex;
            gap: 10px;
            align-items: flex-start;
            animation: shake 0.35s ease;
        }

        @keyframes shake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-5px); }
            75% { transform: translateX(5px); }
        }

        /* Hasil Perhitungan Kuat Arus */
        .result-panel {
            background: linear-gradient(135deg, var(--primary-light), #F8FAFC);
            border: 2px solid var(--primary-border);
            border-radius: var(--radius-md);
            padding: 20px;
            margin-top: 18px;
        }

        .result-top {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            margin-bottom: 8px;
        }

        .result-title {
            font-size: 0.88rem;
            font-weight: 700;
            color: var(--primary-dark);
            text-transform: uppercase;
            letter-spacing: 0.04em;
        }

        .result-value {
            font-size: 2rem;
            font-weight: 800;
            color: var(--primary);
            line-height: 1.1;
        }

        .result-subvalue {
            font-size: 0.88rem;
            font-weight: 600;
            color: var(--text-muted);
        }

        .calculation-steps {
            margin-top: 12px;
            padding-top: 12px;
            border-top: 1px dashed var(--primary-border);
            font-size: 0.9rem;
            color: var(--text-main);
            font-weight: 500;
        }

        /* Kotak Penjelasan Hasil Percobaan */
        .insight-box {
            margin-top: 20px;
            background-color: var(--accent-light);
            border: 1px solid #FDE68A;
            border-left: 5px solid var(--accent);
            border-radius: var(--radius-md);
            padding: 18px 20px;
        }

        .insight-box h4 {
            font-size: 0.95rem;
            font-weight: 800;
            color: #92400E;
            margin-bottom: 6px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .insight-box p {
            font-size: 0.92rem;
            color: #78350F;
            line-height: 1.55;
        }

        /* ==========================================================================
           7. GRAFIK HUBUNGAN V vs I & TABEL PENGAMATAN
           ========================================================================== */
        .graph-grid {
            display: grid;
            grid-template-columns: 1.2fr 0.8fr;
            gap: 24px;
        }

        .canvas-container {
            position: relative;
            width: 100%;
            background: #FFFFFF;
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 16px;
        }

        canvas#ohmChart {
            width: 100%;
            height: 360px;
            display: block;
        }

        .graph-actions {
            display: flex;
            flex-wrap: wrap;
            gap: 10px;
            margin-top: 16px;
            justify-content: space-between;
            align-items: center;
        }

        .table-wrapper {
            max-height: 340px;
            overflow-y: auto;
            border: 1px solid var(--border-color);
            border-radius: var(--radius-md);
            margin-top: 14px;
        }

        table.data-table {
            width: 100%;
            border-collapse: collapse;
            font-size: 0.88rem;
            text-align: center;
        }

        table.data-table th {
            background-color: var(--bg-subtle);
            color: var(--text-main);
            font-weight: 700;
            padding: 11px 8px;
            position: sticky;
            top: 0;
            border-bottom: 1px solid var(--border-color);
        }

        table.data-table td {
            padding: 10px 8px;
            border-bottom: 1px solid var(--border-color);
            color: var(--text-muted);
            font-weight: 600;
        }

        table.data-table tr:last-child td {
            border-bottom: none;
        }

        .empty-table-msg {
            padding: 28px 16px;
            text-align: center;
            color: var(--text-light);
            font-size: 0.88rem;
        }

        /* ==========================================================================
           8. KUIS INTERAKTIF (5 SOAL)
           ========================================================================== */
        .quiz-container {
            max-width: 820px;
            margin: 0 auto;
        }

        .quiz-progress-bar {
            width: 100%;
            height: 10px;
            background-color: var(--bg-subtle);
            border-radius: 999px;
            overflow: hidden;
            margin-bottom: 24px;
        }

        .quiz-progress-fill {
            height: 100%;
            background: linear-gradient(90deg, var(--primary), #3B82F6);
            width: 20%;
            transition: width 0.35s ease;
        }

        .quiz-meta {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 12px;
            font-size: 0.9rem;
            font-weight: 700;
            color: var(--text-muted);
        }

        .question-text {
            font-size: 1.15rem;
            font-weight: 700;
            color: var(--text-main);
            margin-bottom: 20px;
            line-height: 1.5;
        }

        .options-list {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option-btn {
            width: 100%;
            text-align: left;
            background-color: var(--bg-body);
            border: 2px solid var(--border-color);
            border-radius: var(--radius-md);
            padding: 14px 18px;
            font-family: inherit;
            font-size: 0.96rem;
            font-weight: 600;
            color: var(--text-main);
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 14px;
            transition: var(--transition);
        }

        .option-btn:hover:not(:disabled) {
            border-color: var(--primary);
            background-color: var(--primary-light);
        }

        .option-letter {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            background: white;
            border: 1px solid var(--border-color);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 0.88rem;
            flex-shrink: 0;
        }

        .option-btn.correct {
            background-color: var(--success-light);
            border-color: var(--success);
            color: #065F46;
        }

        .option-btn.correct .option-letter {
            background-color: var(--success);
            color: white;
            border-color: var(--success);
        }

        .option-btn.wrong {
            background-color: var(--danger-light);
            border-color: var(--danger);
            color: #991B1B;
        }

        .option-btn.wrong .option-letter {
            background-color: var(--danger);
            color: white;
            border-color: var(--danger);
        }

        .option-btn:disabled {
            cursor: default;
        }

        .feedback-box {
            display: none;
            margin-top: 20px;
            padding: 16px 18px;
            border-radius: var(--radius-md);
            font-size: 0.92rem;
            line-height: 1.55;
        }

        .feedback-box.show {
            display: block;
        }

        .feedback-box.correct {
            background-color: var(--success-light);
            border: 1px solid #A7F3D0;
            color: #065F46;
        }

        .feedback-box.wrong {
            background-color: var(--danger-light);
            border: 1px solid #FECACA;
            color: #991B1B;
        }

        .quiz-footer {
            margin-top: 24px;
            display: flex;
            justify-content: flex-end;
        }

        .quiz-score-screen {
            text-align: center;
            padding: 20px 10px;
            display: none;
        }

        .score-circle {
            width: 120px;
            height: 120px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--primary), #3B82F6);
            color: white;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            margin: 0 auto 20px;
            box-shadow: 0 10px 25px rgba(37, 99, 235, 0.3);
        }

        .score-circle span:first-child {
            font-size: 2.2rem;
            font-weight: 800;
            line-height: 1;
        }

        .score-circle span:last-child {
            font-size: 0.8rem;
            opacity: 0.9;
            margin-top: 4px;
        }

        /* ==========================================================================
           9. FOOTER
           ========================================================================== */
        footer {
            background-color: #0F172A;
            color: #94A3B8;
            padding: 36px 0;
            text-align: center;
            font-size: 0.9rem;
            margin-top: 40px;
        }

        footer strong {
            color: white;
        }

        /* ==========================================================================
           10. RESPONSIVE BREAKPOINTS (TABLET & SMARTPHONE)
           ========================================================================== */
        @media (max-width: 960px) {
            .hero-grid,
            .lab-grid,
            .graph-grid {
                grid-template-columns: 1fr;
            }

            .concept-grid {
                grid-template-columns: 1fr;
            }

            .hero {
                padding: 40px 0 48px;
            }
        }

        @media (max-width: 600px) {
            .nav-links {
                display: none;
            }

            .card {
                padding: 20px;
            }

            .result-value {
                font-size: 1.65rem;
            }

            canvas#ohmChart {
                height: 290px;
            }
        }
    </style>
</head>
<body>

    <!-- NAVBAR -->
    <header class="navbar">
        <div class="container navbar-inner">
            <a href="#" class="brand">
                <div class="brand-icon" aria-hidden="true">
                    <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round">
                        <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
                    </svg>
                </div>
                <span>LabIPA<span style="color: var(--primary);">.Ohm</span></span>
            </a>
            <nav class="nav-links" aria-label="Navigasi Utama">
                <a href="#materi">Konsep Dasar</a>
                <a href="#laboratorium">Simulasi Lab</a>
                <a href="#grafik">Grafik V–I</a>
                <a href="#kuis">Kuis Mandiri</a>
            </nav>
        </div>
    </header>

    <!-- HERO SECTION -->
    <section class="hero">
        <div class="container hero-grid">
            <div>
                <div class="badge-kurikulum">
                    <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M22 10v6M2 10l10-5 10 5-10 5z"/><path d="M6 12v5c3 3 9 3 12 0v-5"/></svg>
                    Media Pembelajaran IPA SMP • Listrik Dinamis
                </div>
                <h1>Laboratorium Maya Interaktif Hukum Ohm</h1>
                <p>
                    Amati secara langsung bagaimana perubahan <strong>tegangan listrik (Volt)</strong> dan <strong>hambatan penghantar (Ohm)</strong> memengaruhi besar <strong>kuat arus listrik (Ampere)</strong> dalam suatu rangkaian tertutup.
                </p>
                <div class="hero-actions">
                    <a href="#laboratorium" class="btn btn-accent">
                        Mulai Percobaan Lab
                        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><line x1="5" y1="12" x2="19" y2="12"/><polyline points="12 5 19 12 12 19"/></svg>
                    </a>
                    <a href="#kuis" class="btn btn-outline-white">Uji Pemahaman (5 Soal)</a>
                </div>
            </div>

            <!-- Visualisasi Segitiga Hukum Ohm -->
            <div class="formula-hero-card">
                <h3>Segitiga Ajaib Hukum Ohm</h3>
                <svg width="210" height="175" viewBox="0 0 220 185" style="margin: 0 auto; display: block;">
                    <!-- Segitiga Utama -->
                    <polygon points="110,12 18,170 202,170" fill="rgba(255,255,255,0.12)" stroke="#FDE68A" stroke-width="3" stroke-linejoin="round"/>
                    <!-- Garis Pembagi Horizontal & Vertikal -->
                    <line x1="62" y1="95" x2="158" y2="95" stroke="#FDE68A" stroke-width="2.5"/>
                    <line x1="110" y1="95" x2="110" y2="170" stroke="#FDE68A" stroke-width="2.5"/>
                    <!-- Huruf V, I, R -->
                    <text x="110" y="72" text-anchor="middle" fill="#FDE68A" font-size="34" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">V</text>
                    <text x="76" y="146" text-anchor="middle" fill="#FFFFFF" font-size="32" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">I</text>
                    <text x="144" y="146" text-anchor="middle" fill="#FFFFFF" font-size="32" font-weight="800" font-family="Plus Jakarta Sans, sans-serif">R</text>
                    <text x="110" y="144" text-anchor="middle" fill="#FDE68A" font-size="18" font-weight="700">×</text>
                </svg>
                <p style="font-size: 0.85rem; margin-top: 10px; color: #E2E8F0; margin-bottom: 0;">
                    <strong>I = V / R</strong> &nbsp;|&nbsp; <strong>V = I × R</strong> &nbsp;|&nbsp; <strong>R = V / I</strong>
                </p>
            </div>
        </div>
    </section>

    <!-- SECTION 1: PENJELASAN SINGKAT HUKUM OHM -->
    <section id="materi">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Konsep Dasar IPA</span>
                <h2 class="section-title">Apa Itu Hukum Ohm?</h2>
                <p class="section-subtitle">
                    Ditemukan oleh fisikawan Jerman <strong>Georg Simon Ohm</strong> pada tahun 1827, Hukum Ohm menyatakan bahwa <em>kuat arus listrik (I) yang mengalir melalui suatu penghantar berbanding lurus dengan beda potensial/tegangan (V) dan berbanding terbalik dengan hambatannya (R)</em>, pada suhu tetap.
                </p>
            </div>

            <div class="concept-grid">
                <div class="concept-item">
                    <div class="symbol-badge symbol-v">V</div>
                    <h3>Tegangan Listrik (Volt)</h3>
                    <p>Energi potensial listrik per satuan muatan yang mendorong elektron mengalir dari kutub berpotensial tinggi ke rendah.</p>
                    <span class="formula-pill">Satuan: Volt (V) • Alat: Voltmeter</span>
                </div>

                <div class="concept-item">
                    <div class="symbol-badge symbol-i">I</div>
                    <h3>Kuat Arus Listrik (Ampere)</h3>
                    <p>Banyaknya muatan listrik yang mengalir melalui penampang penghantar setiap satu detik.</p>
                    <span class="formula-pill">Satuan: Ampere (A) • Rumus: I = V / R</span>
                </div>

                <div class="concept-item">
                    <div class="symbol-badge symbol-r">R</div>
                    <h3>Hambatan Listrik (Ohm)</h3>
                    <p>Ukuran seberapa besar suatu komponen atau kawat menahan aliran arus listrik yang melewatinya.</p>
                    <span class="formula-pill">Satuan: Ohm (Ω) • Alat: Ohmmeter</span>
                </div>
            </div>
        </div>
    </section>

    <!-- SECTION 2: LABORATORIUM MAYA INTERAKTIF -->
    <section id="laboratorium" style="padding-top: 12px;">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Eksperimen Interaktif</span>
                <h2 class="section-title">Simulasi Rangkaian Listrik Sederhana</h2>
                <p class="section-subtitle">
                    Ubah nilai tegangan sumber (baterai) dan hambatan (resistor), lalu amati perubahan laju aliran arus listrik serta terang redupnya lampu indikator.
                </p>
            </div>

            <div class="lab-grid">
                <!-- KOLOM KIRI: VISUALISASI RANGKAIAN LISTRIK -->
                <div class="circuit-box">
                    <div class="circuit-toolbar">
                        <div class="circuit-status">
                            <span class="status-dot" id="statusDot"></span>
                            <span id="statusText">Rangkaian Tertutup (Arus Mengalir)</span>
                        </div>
                        <button type="button" class="switch-btn active" id="toggleSwitchBtn" aria-pressed="true">
                            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><path d="M18.36 6.64a9 9 0 1 1-12.73 0"/><line x1="12" y1="2" x2="12" y2="12"/></svg>
                            <span id="switchLabel">Saklar: ON</span>
                        </button>
                    </div>

                    <div class="svg-wrapper">
                        <!-- SVG Rangkaian Listrik Interaktif -->
                        <svg id="circuitSvg" viewBox="0 0 620 380" role="img" aria-label="Visualisasi rangkaian listrik sederhana dengan baterai, saklar, resistor, lampu, dan amperemeter">
                            <defs>
                                <!-- Efek Cahaya Lampu -->
                                <radialGradient id="bulbGlow" cx="50%" cy="50%" r="50%">
                                    <stop offset="0%" stop-color="#FDE047" stop-opacity="0.95"/>
                                    <stop offset="45%" stop-color="#F59E0B" stop-opacity="0.45"/>
                                    <stop offset="100%" stop-color="#F59E0B" stop-opacity="0"/>
                                </radialGradient>
                            </defs>

                            <!-- Grid Latar Belakang Halus -->
                            <g stroke="rgba(148, 163, 184, 0.08)" stroke-width="1">
                                <line x1="0" y1="60" x2="620" y2="60"/>
                                <line x1="0" y1="140" x2="620" y2="140"/>
                                <line x1="0" y1="220" x2="620" y2="220"/>
                                <line x1="0" y1="300" x2="620" y2="300"/>
                                <line x1="120" y1="0" x2="120" y2="380"/>
                                <line x1="310" y1="0" x2="310" y2="380"/>
                                <line x1="500" y1="0" x2="500" y2="380"/>
                            </g>

                            <!-- Kawat Penghantar Utama (Loop Persegi Panjang) -->
                            <!-- Jalur: (110, 90) -> (510, 90) -> (510, 290) -> (110, 290) -> tutup -->
                            <path id="wirePath" d="M 110 90 L 510 90 L 510 290 L 110 290 Z" fill="none" stroke="#475569" stroke-width="6" stroke-linejoin="round"/>
                            
                            <!-- Lapisan Highlight Kawat Saat Aktif -->
                            <path id="activeWireGlow" d="M 110 90 L 510 90 L 510 290 L 110 290 Z" fill="none" stroke="#38BDF8" stroke-width="2.5" stroke-linejoin="round" opacity="0.5"/>

                            <!-- Grup Partikel Arus Konvensional (+ ke -) -->
                            <g id="currentParticles"></g>

                            <!-- 1. KOMPONEN BATERAI (KIRI: x=110, y=190) -->
                            <g transform="translate(110, 190)">
                                <rect x="-36" y="-56" width="72" height="112" rx="10" fill="#1E293B" stroke="#64748B" stroke-width="2"/>
                                <!-- Terminal Atas (+) -->
                                <rect x="-12" y="-64" width="24" height="8" rx="2" fill="#F59E0B"/>
                                <!-- Badan Baterai -->
                                <rect x="-26" y="-44" width="52" height="30" rx="4" fill="#F59E0B"/>
                                <rect x="-26" y="-14" width="52" height="58" rx="4" fill="#334155"/>
                                <!-- Tanda + dan - -->
                                <text x="0" y="-24" text-anchor="middle" fill="#0F172A" font-weight="800" font-size="16" font-family="Plus Jakarta Sans">+</text>
                                <text x="0" y="34" text-anchor="middle" fill="#94A3B8" font-weight="800" font-size="18" font-family="Plus Jakarta Sans">−</text>
                                <!-- Label Nilai Tegangan -->
                                <rect x="-46" y="64" width="92" height="24" rx="6" fill="#0F172A" stroke="#F59E0B" stroke-width="1.2"/>
                                <text id="svgVoltText" x="0" y="80" text-anchor="middle" fill="#FDE047" font-weight="700" font-size="12" font-family="Plus Jakarta Sans">V = 12.0 V</text>
                            </g>

                            <!-- 2. KOMPONEN SAKLAR (ATAS KIRI: x=220, y=90) -->
                            <g id="svgSwitchGroup" transform="translate(220, 90)" style="cursor: pointer;">
                                <rect x="-42" y="-24" width="84" height="48" rx="8" fill="#1E293B" stroke="#475569" stroke-width="1.5"/>
                                <circle cx="-24" cy="0" r="5" fill="#94A3B8"/>
                                <circle cx="24" cy="0" r="5" fill="#94A3B8"/>
                                <!-- Tuas Saklar -->
                                <line id="switchBlade" x1="-24" y1="0" x2="24" y2="0" stroke="#10B981" stroke-width="4" stroke-linecap="round"/>
                                <text x="0" y="-32" text-anchor="middle" fill="#CBD5E1" font-size="11" font-weight="600" font-family="Plus Jakarta Sans">SAKLAR</text>
                            </g>

                            <!-- 3. AMPEREMETER DIGITAL (ATAS KANAN: x=395, y=90) -->
                            <g transform="translate(395, 90)">
                                <rect x="-56" y="-28" width="112" height="56" rx="10" fill="#0F172A" stroke="#38BDF8" stroke-width="2"/>
                                <text x="0" y="-11" text-anchor="middle" fill="#7DD3FC" font-size="9.5" font-weight="700" letter-spacing="0.06em" font-family="Plus Jakarta Sans">AMPEREMETER</text>
                                <text id="svgAmpText" x="0" y="13" text-anchor="middle" fill="#38BDF8" font-size="16" font-weight="800" font-family="Plus Jakarta Sans">0.60 A</text>
                            </g>

                            <!-- 4. LAMPU INDIKATOR BEBAN (KANAN: x=510, y=190) -->
                            <g transform="translate(510, 190)">
                                <!-- Cahaya Pijar Dinamis -->
                                <circle id="bulbLightHalo" cx="0" cy="0" r="65" fill="url(#bulbGlow)" opacity="0.5"/>
                                <!-- Kaca Bohlam -->
                                <circle id="bulbGlass" cx="0" cy="0" r="26" fill="#334155" stroke="#94A3B8" stroke-width="2.5"/>
                                <!-- Filamen Dalam -->
                                <path d="M -10 8 L -5 -6 L 0 4 L 5 -6 L 10 8" fill="none" stroke="#FDE047" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
                                <text x="40" y="4" fill="#CBD5E1" font-size="11" font-weight="600" font-family="Plus Jakarta Sans">Lampu</text>
                            </g>

                            <!-- 5. RESISTOR DENGAN GELANG WARNA DINAMIS (BAWAH: x=310, y=290) -->
                            <g transform="translate(310, 290)">
                                <!-- Badan Resistor -->
                                <rect x="-64" y="-20" width="128" height="40" rx="12" fill="#E2E8F0" stroke="#64748B" stroke-width="2"/>
                                <!-- 3 Gelang Warna Kode Resistor -->
                                <rect id="band1" x="-38" y="-19" width="10" height="38" fill="#EF4444"/>
                                <rect id="band2" x="-16" y="-19" width="10" height="38" fill="#1E293B"/>
                                <rect id="band3" x="6" y="-19" width="10" height="38" fill="#1E293B"/>
                                <rect x="34" y="-19" width="8" height="38" fill="#D97706"/>
                                <!-- Label Nilai Hambatan -->
                                <rect x="-54" y="28" width="108" height="24" rx="6" fill="#0F172A" stroke="#F472B6" stroke-width="1.2"/>
                                <text id="svgOhmText" x="0" y="44" text-anchor="middle" fill="#F9A8D4" font-weight="700" font-size="12" font-family="Plus Jakarta Sans">R = 20 Ω</text>
                            </g>
                        </svg>
                    </div>

                    <div class="circuit-legend">
                        <div class="legend-item">
                            <span class="legend-dot" style="background: #FDE047;"></span>
                            <span>Arah Arus Listrik Konvensional (+ ke −)</span>
                        </div>
                        <div class="legend-item">
                            <span class="legend-dot" style="background: #38BDF8;"></span>
                            <span>Kecepatan titik = Besar Kuat Arus (I)</span>
                        </div>
                    </div>
                </div>

                <!-- KOLOM KANAN: PANEL KONTROL & HASIL PERHITUNGAN -->
                <div class="card">
                    <!-- Input 1: Tegangan (V) -->
                    <div class="control-group">
                        <div class="control-header">
                            <label for="voltInput" class="control-label">
                                <span style="color: #D97706;">⚡</span> Tegangan Listrik (V)
                            </label>
                            <div class="input-unit-box" id="voltBox">
                                <input type="number" id="voltInput" min="0" max="24" step="0.5" value="12" aria-label="Input tegangan dalam Volt">
                                <span class="unit-tag">Volt</span>
                            </div>
                        </div>
                        <input type="range" id="voltSlider" min="0" max="24" step="0.5" value="12" aria-label="Slider tegangan">
                        <div class="range-ticks">
                            <span>0 V</span>
                            <span>6 V</span>
                            <span>12 V</span>
                            <span>18 V</span>
                            <span>24 V</span>
                        </div>
                    </div>

                    <!-- Input 2: Hambatan (R) -->
                    <div class="control-group">
                        <div class="control-header">
                            <label for="ohmInput" class="control-label">
                                <span style="color: #BE185D;">🛑</span> Hambatan Listrik (R)
                            </label>
                            <div class="input-unit-box" id="ohmBox">
                                <input type="number" id="ohmInput" min="1" max="100" step="1" value="20" aria-label="Input hambatan dalam Ohm">
                                <span class="unit-tag">Ohm (Ω)</span>
                            </div>
                        </div>
                        <input type="range" id="ohmSlider" min="1" max="100" step="1" value="20" aria-label="Slider hambatan">
                        <div class="range-ticks">
                            <span>1 Ω</span>
                            <span>25 Ω</span>
                            <span>50 Ω</span>
                            <span>75 Ω</span>
                            <span>100 Ω</span>
                        </div>

                        <!-- Validasi Hambatan > 0 -->
                        <div class="validation-alert" id="ohmValidationAlert" role="alert">
                            <span style="font-size: 1.1rem;">⚠️</span>
                            <div>
                                <strong>Nilai Hambatan Tidak Valid!</strong><br>
                                Dalam Hukum Ohm (<em>I = V / R</em>), hambatan <strong>R harus lebih besar dari 0 Ω</strong>. Jika R = 0 Ω, terjadi <em>korsleting (hubung singkat)</em> karena pembagian dengan nol tidak terdefinisi!
                            </div>
                        </div>
                    </div>

                    <!-- Kotak Output Perhitungan I = V / R -->
                    <div class="result-panel">
                        <div class="result-top">
                            <span class="result-title">Kuat Arus Listrik (I)</span>
                            <span class="result-subvalue" id="milliAmpDisplay">600 mA</span>
                        </div>
                        <div class="result-value" id="ampDisplay">0.60 A</div>
                        <div class="calculation-steps" id="formulaSteps">
                            Rumus: <strong>I = V / R</strong> = 12 V / 20 Ω = <strong>0.60 Ampere</strong>
                        </div>
                    </div>

                    <!-- Penjelasan Dinamis Hasil Percobaan -->
                    <div class="insight-box">
                        <h4>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="12" cy="12" r="10"/><line x1="12" y1="16" x2="12" y2="12"/><line x1="12" y1="8" x2="12.01" y2="8"/></svg>
                            Analisis Hasil Percobaan
                        </h4>
                        <p id="experimentExplanation">
                            Pada tegangan <strong>12 V</strong> dan hambatan <strong>20 Ω</strong>, arus mengalir sebesar <strong>0.60 A</strong>. Coba naikkan tegangan secara bertahap dan amati bahwa kuat arus ikut meningkat secara sebanding!
                        </p>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SECTION 3: GRAFIK HUBUNGAN V DAN I PADA HAMBATAN TETAP -->
    <section id="grafik">
        <div class="container">
            <div class="section-header">
                <span class="section-tag">Analisis Data Grafik</span>
                <h2 class="section-title">Grafik Hubungan Tegangan (V) dan Kuat Arus (I)</h2>
                <p class="section-subtitle">
                    Garis biru menunjukkan hubungan linear <strong>I terhadap V</strong> pada nilai hambatan tetap saat ini (<strong id="chartFixedRLabel">R = 20 Ω</strong>). Klik <em>"Catat Titik Percobaan"</em> untuk merekam data pengamatanmu ke grafik dan tabel!
                </p>
            </div>

            <div class="graph-grid">
                <!-- Grafik Kartesius HTML5 Canvas -->
                <div class="card">
                    <div class="canvas-container">
                        <canvas id="ohmChart"></canvas>
                    </div>
                    <div class="graph-actions">
                        <div style="display: flex; gap: 10px; flex-wrap: wrap;">
                            <button type="button" class="btn btn-primary" id="recordPointBtn">
                                <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="16"/><line x1="8" y1="12" x2="16" y2="12"/></svg>
                                Catat Titik Percobaan
                            </button>
                            <button type="button" class="btn btn-secondary" id="clearPointsBtn">
                                Hapus Data
                            </button>
                        </div>
                        <span style="font-size: 0.82rem; color: var(--text-light); font-weight: 600;">
                            Kemiringan garis = 1 / R
                        </span>
                    </div>
                </div>

                <!-- Tabel Hasil Pengamatan Siswa -->
                <div class="card">
                    <h3 style="font-size: 1.1rem; font-weight: 800; margin-bottom: 6px;">Tabel Data Pengamatan</h3>
                    <p style="font-size: 0.86rem; color: var(--text-muted);">
                        Bandingkan nilai <strong>V / I</strong> pada setiap percobaan dengan hambatan yang sama. Hasilnya akan selalu konstan!
                    </p>

                    <div class="table-wrapper">
                        <table class="data-table">
                            <thead>
                                <tr>
                                    <th>No</th>
                                    <th>Tegangan (V)</th>
                                    <th>Hambatan (Ω)</th>
                                    <th>Kuat Arus (A)</th>
                                </tr>
                            </thead>
                            <tbody id="observationTableBody">
                                <tr id="emptyRow">
                                    <td colspan="4" class="empty-table-msg">
                                        Belum ada data tercatat.<br>Ubah tegangan di laboratorium lalu klik <strong>"Catat Titik Percobaan"</strong>.
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- SECTION 4: KUIS INTERAKTIF (5 SOAL) -->
    <section id="kuis">
        <div class="container">
            <div class="section-header" style="text-align: center;">
                <span class="section-tag">Evaluasi Pemahaman</span>
                <h2 class="section-title">Kuis Interaktif Hukum Ohm (5 Soal)</h2>
                <p class="section-subtitle" style="margin: 0 auto;">
                    Uji pemahamanmu mengenai konsep dan penerapan rumus Hukum Ohm setelah melakukan simulasi di laboratorium maya.
                </p>
            </div>

            <div class="card quiz-container">
                <!-- Layar Soal Aktif -->
                <div id="quizActiveScreen">
                    <div class="quiz-meta">
                        <span id="questionCounter">Soal 1 dari 5</span>
                        <span id="currentScoreBadge" style="color: var(--primary);">Skor: 0</span>
                    </div>
                    <div class="quiz-progress-bar">
                        <div class="quiz-progress-fill" id="quizProgressFill"></div>
                    </div>

                    <div class="question-text" id="questionText">Memuat pertanyaan...</div>
                    <div class="options-list" id="optionsList"></div>

                    <div class="feedback-box" id="quizFeedback"></div>

                    <div class="quiz-footer">
                        <button type="button" class="btn btn-primary" id="nextQuestionBtn" style="display: none;">
                            Soal Berikutnya
                            <svg width="17" height="17" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="9 18 15 12 9 6"/></svg>
                        </button>
                    </div>
                </div>

                <!-- Layar Hasil Akhir Kuis -->
                <div class="quiz-score-screen" id="quizScoreScreen">
                    <div class="score-circle">
                        <span id="finalScoreText">100</span>
                        <span>POIN</span>
                    </div>
                    <h3 id="scorePredicate" style="font-size: 1.4rem; font-weight: 800; margin-bottom: 8px;">Luar Biasa!</h3>
                    <p id="scoreSummaryText" style="color: var(--text-muted); max-width: 480px; margin: 0 auto 24px;">
                        Kamu menjawab benar 5 dari 5 soal dengan sangat baik.
                    </p>
                    <button type="button" class="btn btn-primary" id="restartQuizBtn">
                        Ulangi Kuis
                    </button>
                </div>
            </div>
        </div>
    </section>

    <!-- FOOTER -->
    <footer>
        <div class="container">
            <p><strong>Laboratorium Maya IPA SMP — Hukum Ohm</strong></p>
            <p style="margin-top: 6px; font-size: 0.84rem;">
                Dikembangkan untuk pembelajaran interaktif Listrik Dinamis • Siap dipublikasikan di GitHub Pages & Vercel
            </p>
        </div>
    </footer>

    <!-- ==========================================================================
         JAVASCRIPT MURNI (LOGIKA SIMULASI, ANIMASI RANGKAIAN, GRAFIK, & KUIS)
         ========================================================================== -->
    <script>
        (function () {
            'use strict';

            /* ----------------------------------------------------------------------
               1. STATE APLIKASI LABORATORIUM
               ---------------------------------------------------------------------- */
            const state = {
                voltage: 12.0,       // Volt (0 - 24 V)
                resistance: 20.0,    // Ohm (> 0, default 1 - 100 Ohm)
                current: 0.60,       // Ampere (V / R)
                isSwitchClosed: true,
                isValid: true,
                lastChanged: 'init', // 'voltage' | 'resistance' | 'switch' | 'init'
                recordedPoints: []   // Array { v, r, i }
            };

            /* ----------------------------------------------------------------------
               2. REFERENSI ELEMEN DOM
               ---------------------------------------------------------------------- */
            const voltInput = document.getElementById('voltInput');
            const voltSlider = document.getElementById('voltSlider');
            const voltBox = document.getElementById('voltBox');

            const ohmInput = document.getElementById('ohmInput');
            const ohmSlider = document.getElementById('ohmSlider');
            const ohmBox = document.getElementById('ohmBox');
            const ohmValidationAlert = document.getElementById('ohmValidationAlert');

            const ampDisplay = document.getElementById('ampDisplay');
            const milliAmpDisplay = document.getElementById('milliAmpDisplay');
            const formulaSteps = document.getElementById('formulaSteps');
            const experimentExplanation = document.getElementById('experimentExplanation');

            // Elemen SVG Rangkaian
            const toggleSwitchBtn = document.getElementById('toggleSwitchBtn');
            const svgSwitchGroup = document.getElementById('svgSwitchGroup');
            const switchLabel = document.getElementById('switchLabel');
            const switchBlade = document.getElementById('switchBlade');
            const statusDot = document.getElementById('statusDot');
            const statusText = document.getElementById('statusText');
            const activeWireGlow = document.getElementById('activeWireGlow');
            const svgVoltText = document.getElementById('svgVoltText');
            const svgOhmText = document.getElementById('svgOhmText');
            const svgAmpText = document.getElementById('svgAmpText');
            const bulbLightHalo = document.getElementById('bulbLightHalo');
            const bulbGlass = document.getElementById('bulbGlass');
            const band1 = document.getElementById('band1');
            const band2 = document.getElementById('band2');
            const band3 = document.getElementById('band3');
            const particlesContainer = document.getElementById('currentParticles');

            // Elemen Grafik & Tabel
            const chartCanvas = document.getElementById('ohmChart');
            const ctx = chartCanvas.getContext('2d');
            const chartFixedRLabel = document.getElementById('chartFixedRLabel');
            const recordPointBtn = document.getElementById('recordPointBtn');
            const clearPointsBtn = document.getElementById('clearPointsBtn');
            const observationTableBody = document.getElementById('observationTableBody');

            /* ----------------------------------------------------------------------
               3. INISIALISASI PARTIKEL ARUS PADA RANGKAIAN SVG
               ---------------------------------------------------------------------- */
            // Lintasan keliling persegi panjang: (110,90) -> (510,90) -> (510,290) -> (110,290)
            // Lebar = 400, Tinggi = 200, Total keliling = 1200 px
            const PERIMETER = 1200;
            const PARTICLE_COUNT = 24;
            const particles = [];

            function initParticles() {
                particlesContainer.innerHTML = '';
                particles.length = 0;
                for (let i = 0; i < PARTICLE_COUNT; i++) {
                    const circle = document.createElementNS('http://www.w3.org/2000/svg', 'circle');
                    circle.setAttribute('r', '4.2');
                    circle.setAttribute('fill', '#FDE047');
                    circle.setAttribute('stroke', '#B45309');
                    circle.setAttribute('stroke-width', '1');
                    particlesContainer.appendChild(circle);

                    particles.push({
                        el: circle,
                        distance: (i / PARTICLE_COUNT) * PERIMETER
                    });
                }
            }

            function getPointOnCircuit(dist) {
                const d = ((dist % PERIMETER) + PERIMETER) % PERIMETER;
                if (d <= 400) {
                    // Sisi atas: kiri ke kanan (110 -> 510, y=90)
                    return { x: 110 + d, y: 90 };
                } else if (d <= 600) {
                    // Sisi kanan: atas ke bawah (x=510, 90 -> 290)
                    return { x: 510, y: 90 + (d - 400) };
                } else if (d <= 1000) {
                    // Sisi bawah: kanan ke kiri (510 -> 110, y=290)
                    return { x: 510 - (d - 600), y: 290 };
                } else {
                    // Sisi kiri: bawah ke atas (x=110, 290 -> 90)
                    return { x: 110, y: 290 - (d - 1000) };
                }
            }

            let lastFrameTime = performance.now();
            function animateCircuit(now) {
                const dt = (now - lastFrameTime) / 1000;
                lastFrameTime = now;

                const effectiveCurrent = (state.isSwitchClosed && state.isValid) ? state.current : 0;
                // Kecepatan piksel per detik sebanding dengan kuat arus
                const speed = Math.min(effectiveCurrent * 140, 480);

                for (let i = 0; i < particles.length; i++) {
                    const p = particles[i];
                    if (speed > 0.01) {
                        p.distance = (p.distance + speed * dt) % PERIMETER;
                        p.el.setAttribute('opacity', '0.95');
                    } else {
                        p.el.setAttribute('opacity', '0.35');
                    }
                    const pos = getPointOnCircuit(p.distance);
                    p.el.setAttribute('cx', pos.x.toFixed(1));
                    p.el.setAttribute('cy', pos.y.toFixed(1));
                }

                requestAnimationFrame(animateCircuit);
            }

            /* ----------------------------------------------------------------------
               4. UPDATE KODE WARNA GELANG RESISTOR SESUAI NILAI R
               ---------------------------------------------------------------------- */
            const resistorColors = [
                '#0F172A', // 0 Hitam
                '#78350F', // 1 Cokelat
                '#EF4444', // 2 Merah
                '#F97316', // 3 Oranye
                '#EAB308', // 4 Kuning
                '#22C55E', // 5 Hijau
                '#3B82F6', // 6 Biru
                '#A855F7', // 7 Ungu
                '#64748B', // 8 Abu-abu
                '#FFFFFF'  // 9 Putih
            ];

            function updateResistorBands(rValue) {
                const rounded = Math.max(1, Math.min(999, Math.round(rValue)));
                if (rounded < 10) {
                    band1.setAttribute('fill', resistorColors[0]);
                    band2.setAttribute('fill', resistorColors[rounded]);
                    band3.setAttribute('fill', resistorColors[0]);
                } else if (rounded < 100) {
                    const d1 = Math.floor(rounded / 10);
                    const d2 = rounded % 10;
                    band1.setAttribute('fill', resistorColors[d1]);
                    band2.setAttribute('fill', resistorColors[d2]);
                    band3.setAttribute('fill', resistorColors[0]);
                } else {
                    const d1 = Math.floor(rounded / 100);
                    const d2 = Math.floor((rounded % 100) / 10);
                    band1.setAttribute('fill', resistorColors[d1]);
                    band2.setAttribute('fill', resistorColors[d2]);
                    band3.setAttribute('fill', resistorColors[1]);
                }
            }

            /* ----------------------------------------------------------------------
               5. VALIDASI & KALKULASI HUKUM OHM (I = V / R)
               ---------------------------------------------------------------------- */
            function updateSimulation() {
                const rawV = parseFloat(voltInput.value);
                const rawR = parseFloat(ohmInput.value);

                // Validasi Tegangan (0 - 24V)
                let validV = !isNaN(rawV) && rawV >= 0;
                if (!validV) {
                    voltBox.classList.add('error');
                } else {
                    voltBox.classList.remove('error');
                    state.voltage = Math.min(24, Math.max(0, rawV));
                }

                // Validasi Ketat Hambatan (R > 0)
                let validR = !isNaN(rawR) && rawR > 0;
                if (!validR) {
                    ohmBox.classList.add('error');
                    ohmValidationAlert.classList.add('show');
                    state.isValid = false;
                } else {
                    ohmBox.classList.remove('error');
                    ohmValidationAlert.classList.remove('show');
                    state.resistance = rawR;
                    state.isValid = validV;
                }

                // Jika input tidak valid, hentikan kalkulasi normal dan beri info aman
                if (!state.isValid) {
                    ampDisplay.textContent = 'Error (R ≤ 0)';
                    milliAmpDisplay.textContent = 'Tak Terdefinisi';
                    formulaSteps.innerHTML = `<span style="color: var(--danger); font-weight: 700;">Perhitungan dihentikan:</span> Masukkan nilai hambatan <strong>R &gt; 0 Ω</strong> untuk menghindari pembagian dengan nol.`;
                    svgAmpText.textContent = 'ERR';
                    bulbLightHalo.setAttribute('opacity', '0');
                    bulbGlass.setAttribute('fill', '#334155');
                    return;
                }

                // Hitung Kuat Arus I = V / R
                state.current = state.voltage / state.resistance;
                const activeCurrent = state.isSwitchClosed ? state.current : 0;

                // Tampilan Angka Kuat Arus
                ampDisplay.textContent = `${activeCurrent.toFixed(2)} A`;
                const mA = activeCurrent * 1000;
                milliAmpDisplay.textContent = `${mA >= 1000 ? mA.toFixed(0) : mA.toFixed(1)} mA`;

                // Langkah Perhitungan Rumus
                if (!state.isSwitchClosed) {
                    formulaSteps.innerHTML = `Saklar terbuka (rangkaian terputus), sehingga <strong>I = 0.00 A</strong> (potensi arus jika ditutup: ${state.voltage.toFixed(1)} V / ${state.resistance} Ω = ${state.current.toFixed(2)} A).`;
                } else {
                    formulaSteps.innerHTML = `Rumus: <strong>I = V / R</strong> = ${state.voltage.toFixed(1)} V / ${state.resistance} Ω = <strong>${state.current.toFixed(2)} Ampere</strong>`;
                }

                // Update Visual SVG
                svgVoltText.textContent = `V = ${state.voltage.toFixed(1)} V`;
                svgOhmText.textContent = `R = ${state.resistance} Ω`;
                svgAmpText.textContent = `${activeCurrent.toFixed(2)} A`;
                updateResistorBands(state.resistance);

                // Kecerahan Lampu (normalisasi arus 0 A - 2.4 A)
                const brightness = Math.min(1, activeCurrent / 1.8);
                bulbLightHalo.setAttribute('opacity', brightness.toFixed(2));
                if (activeCurrent > 0.01) {
                    const yellowAlpha = 0.25 + brightness * 0.75;
                    bulbGlass.setAttribute('fill', `rgba(253, 224, 71, ${yellowAlpha.toFixed(2)})`);
                } else {
                    bulbGlass.setAttribute('fill', '#334155');
                }

                // Update Penjelasan Hasil Percobaan Real-Time
                updateExperimentInsight(activeCurrent);

                // Update Label & Grafik V-I
                chartFixedRLabel.textContent = `R = ${state.resistance} Ω`;
                drawOhmChart();
            }

            function updateExperimentInsight(activeCurrent) {
                if (!state.isSwitchClosed) {
                    experimentExplanation.innerHTML = `<strong>Saklar dalam posisi OFF (Terbuka):</strong> Rangkaian terputus sehingga muatan listrik tidak dapat mengalir. Kuat arus bernilai <strong>0.00 A</strong> dan lampu padam meskipun baterai memiliki tegangan ${state.voltage.toFixed(1)} V.`;
                    return;
                }

                if (state.voltage === 0) {
                    experimentExplanation.innerHTML = `<strong>Tegangan Sumber 0 Volt:</strong> Tanpa adanya beda potensial (tegangan) dari baterai, tidak ada gaya dorong bagi elektron untuk mengalir, sehingga kuat arus <strong>I = 0.00 A</strong>.`;
                    return;
                }

                let trendMsg = '';
                if (state.lastChanged === 'voltage') {
                    trendMsg = `Karena kamu mengubah <strong>tegangan (V)</strong> pada hambatan tetap (${state.resistance} Ω), kuat arus berubah secara <strong>berbanding lurus</strong>. Semakin besar V, semakin besar pula I.`;
                } else if (state.lastChanged === 'resistance') {
                    trendMsg = `Karena kamu mengubah <strong>hambatan (R)</strong> pada tegangan tetap (${state.voltage.toFixed(1)} V), kuat arus berubah secara <strong>berbanding terbalik</strong>. Semakin besar R, semakin kecil arus I yang mengalir.`;
                } else {
                    trendMsg = `Dengan tegangan <strong>${state.voltage.toFixed(1)} V</strong> dan hambatan <strong>${state.resistance} Ω</strong>, perbandingan <em>V / R</em> menghasilkan arus sebesar <strong>${activeCurrent.toFixed(2)} A</strong>.`;
                }

                let lampStatus = activeCurrent >= 1.2 ? 'menyala sangat terang' : (activeCurrent >= 0.4 ? 'menyala cukup terang' : 'menyala redup');
                experimentExplanation.innerHTML = `${trendMsg} Terlihat lampu indikator <strong>${lampStatus}</strong>.`;
            }

            /* ----------------------------------------------------------------------
               6. EVENT LISTENERS KONTROL INPUT & SAKLAR
               ---------------------------------------------------------------------- */
            voltSlider.addEventListener('input', () => {
                voltInput.value = voltSlider.value;
                state.lastChanged = 'voltage';
                updateSimulation();
            });

            voltInput.addEventListener('input', () => {
                const val = parseFloat(voltInput.value);
                if (!isNaN(val) && val >= 0 && val <= 24) {
                    voltSlider.value = val;
                }
                state.lastChanged = 'voltage';
                updateSimulation();
            });

            ohmSlider.addEventListener('input', () => {
                ohmInput.value = ohmSlider.value;
                state.lastChanged = 'resistance';
                updateSimulation();
            });

            ohmInput.addEventListener('input', () => {
                const val = parseFloat(ohmInput.value);
                if (!isNaN(val) && val >= 1 && val <= 100) {
                    ohmSlider.value = val;
                }
                state.lastChanged = 'resistance';
                updateSimulation();
            });

            function toggleSwitch() {
                state.isSwitchClosed = !state.isSwitchClosed;
                state.lastChanged = 'switch';

                toggleSwitchBtn.classList.toggle('active', state.isSwitchClosed);
                toggleSwitchBtn.setAttribute('aria-pressed', String(state.isSwitchClosed));
                switchLabel.textContent = state.isSwitchClosed ? 'Saklar: ON' : 'Saklar: OFF';

                statusDot.classList.toggle('off', !state.isSwitchClosed);
                statusText.textContent = state.isSwitchClosed
                    ? 'Rangkaian Tertutup (Arus Mengalir)'
                    : 'Rangkaian Terbuka (Arus Terputus)';

                if (state.isSwitchClosed) {
                    switchBlade.setAttribute('x2', '24');
                    switchBlade.setAttribute('y2', '0');
                    switchBlade.setAttribute('stroke', '#10B981');
                    activeWireGlow.setAttribute('opacity', '0.5');
                } else {
                    switchBlade.setAttribute('x2', '18');
                    switchBlade.setAttribute('y2', '-18');
                    switchBlade.setAttribute('stroke', '#EF4444');
                    activeWireGlow.setAttribute('opacity', '0');
                }

                updateSimulation();
            }

            toggleSwitchBtn.addEventListener('click', toggleSwitch);
            svgSwitchGroup.addEventListener('click', toggleSwitch);

            /* ----------------------------------------------------------------------
               7. GRAFIK HUBUNGAN V vs I (HTML5 CANVAS MURNI) & TABEL PENGAMATAN
               ---------------------------------------------------------------------- */
            function resizeChartCanvas() {
                const dpr = window.devicePixelRatio || 1;
                const rect = chartCanvas.getBoundingClientRect();
                chartCanvas.width = rect.width * dpr;
                chartCanvas.height = rect.height * dpr;
                ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
                drawOhmChart();
            }

            function drawOhmChart() {
                const rect = chartCanvas.getBoundingClientRect();
                const width = rect.width;
                const height = rect.height;
                if (width === 0 || height === 0) return;

                ctx.clearRect(0, 0, width, height);

                const pad = { top: 28, right: 28, bottom: 48, left: 60 };
                const plotW = width - pad.left - pad.right;
                const plotH = height - pad.top - pad.bottom;

                const maxV = 24; // Sumbu X: 0 - 24 V
                // Skala Sumbu Y dinamis agar garis linear R tetap proporsional & mudah dibaca
                const maxLineI = maxV / Math.max(1, state.resistance);
                const maxI = Math.max(1.2, Math.ceil(maxLineI * 1.15 * 10) / 10);

                const toX = (v) => pad.left + (v / maxV) * plotW;
                const toY = (i) => pad.top + plotH - (i / maxI) * plotH;

                // Gambar Grid Horizontal & Label Sumbu Y (Arus I)
                ctx.font = '600 11px "Plus Jakarta Sans", sans-serif';
                ctx.textAlign = 'right';
                ctx.textBaseline = 'middle';
                const ySteps = 5;
                for (let s = 0; s <= ySteps; s++) {
                    const valI = (maxI / ySteps) * s;
                    const y = toY(valI);

                    ctx.strokeStyle = s === 0 ? '#94A3B8' : '#E2E8F0';
                    ctx.lineWidth = s === 0 ? 1.5 : 1;
                    ctx.beginPath();
                    ctx.moveTo(pad.left, y);
                    ctx.lineTo(pad.left + plotW, y);
                    ctx.stroke();

                    ctx.fillStyle = '#64748B';
                    ctx.fillText(valI.toFixed(2) + ' A', pad.left - 8, y);
                }

                // Gambar Grid Vertikal & Label Sumbu X (Tegangan V)
                ctx.textAlign = 'center';
                ctx.textBaseline = 'top';
                const xSteps = 6; // kelipatan 4V (0, 4, 8, 12, 16, 20, 24)
                for (let s = 0; s <= xSteps; s++) {
                    const valV = (maxV / xSteps) * s;
                    const x = toX(valV);

                    ctx.strokeStyle = s === 0 ? '#94A3B8' : '#E2E8F0';
                    ctx.lineWidth = s === 0 ? 1.5 : 1;
                    ctx.beginPath();
                    ctx.moveTo(x, pad.top);
                    ctx.lineTo(x, pad.top + plotH);
                    ctx.stroke();

                    ctx.fillStyle = '#64748B';
                    ctx.fillText(valV + ' V', x, pad.top + plotH + 8);
                }

                // Judul Sumbu X & Y
                ctx.fillStyle = '#0F172A';
                ctx.font = '700 12px "Plus Jakarta Sans", sans-serif';
                ctx.fillText('Tegangan Listrik, V (Volt)', pad.left + plotW / 2, height - 16);

                ctx.save();
                ctx.translate(16, pad.top + plotH / 2);
                ctx.rotate(-Math.PI / 2);
                ctx.fillText('Kuat Arus, I (Ampere)', 0, 0);
                ctx.restore();

                // Gambar Garis Linear Hukum Ohm (I = V / R pada R tetap)
                if (state.isValid) {
                    ctx.strokeStyle = '#2563EB';
                    ctx.lineWidth = 3;
                    ctx.beginPath();
                    ctx.moveTo(toX(0), toY(0));
                    ctx.lineTo(toX(maxV), toY(maxV / state.resistance));
                    ctx.stroke();

                    // Titik-titik Data yang Sudah Dicatat Siswa
                    state.recordedPoints.forEach((pt) => {
                        if (pt.i <= maxI && pt.v <= maxV) {
                            const px = toX(pt.v);
                            const py = toY(pt.i);
                            ctx.fillStyle = '#10B981';
                            ctx.beginPath();
                            ctx.arc(px, py, 5.5, 0, Math.PI * 2);
                            ctx.fill();
                            ctx.strokeStyle = '#FFFFFF';
                            ctx.lineWidth = 1.5;
                            ctx.stroke();
                        }
                    });

                    // Titik Koordinat Aktif Saat Ini
                    const curI = state.isSwitchClosed ? state.current : 0;
                    const cx = toX(state.voltage);
                    const cy = toY(curI);

                    // Garis Putus-putus Proyeksi ke Sumbu
                    ctx.save();
                    ctx.setLineDash([4, 4]);
                    ctx.strokeStyle = '#F59E0B';
                    ctx.lineWidth = 1.5;
                    ctx.beginPath();
                    ctx.moveTo(cx, cy);
                    ctx.lineTo(cx, toY(0));
                    ctx.moveTo(cx, cy);
                    ctx.lineTo(toX(0), cy);
                    ctx.stroke();
                    ctx.restore();

                    // Lingkaran Titik Aktif
                    ctx.fillStyle = '#F59E0B';
                    ctx.beginPath();
                    ctx.arc(cx, cy, 7.5, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.strokeStyle = '#FFFFFF';
                    ctx.lineWidth = 2.5;
                    ctx.stroke();

                    // Tooltip Koordinat Singkat di Dekat Titik
                    const labelText = `(${state.voltage.toFixed(1)}V, ${curI.toFixed(2)}A)`;
                    const labelX = cx > width - 115 ? cx - 55 : cx + 52;
                    const labelY = cy < 42 ? cy + 18 : cy - 14;

                    ctx.fillStyle = '#0F172A';
                    ctx.font = '700 11px "Plus Jakarta Sans", sans-serif';
                    ctx.textAlign = 'center';
                    ctx.fillText(labelText, labelX, labelY);
                }
            }

            // Mencatat Titik Percobaan ke Tabel & Grafik
            recordPointBtn.addEventListener('click', () => {
                if (!state.isValid) return;
                const activeI = state.isSwitchClosed ? state.current : 0;
                state.recordedPoints.push({
                    v: state.voltage,
                    r: state.resistance,
                    i: activeI
                });
                renderObservationTable();
                drawOhmChart();
            });

            clearPointsBtn.addEventListener('click', () => {
                state.recordedPoints = [];
                renderObservationTable();
                drawOhmChart();
            });

            function renderObservationTable() {
                if (state.recordedPoints.length === 0) {
                    observationTableBody.innerHTML = `
                        <tr id="emptyRow">
                            <td colspan="4" class="empty-table-msg">
                                Belum ada data tercatat.<br>Ubah tegangan di laboratorium lalu klik <strong>"Catat Titik Percobaan"</strong>.
                            </td>
                        </tr>`;
                    return;
                }

                observationTableBody.innerHTML = state.recordedPoints.map((item, idx) => `
                    <tr>
                        <td>${idx + 1}</td>
                        <td>${item.v.toFixed(1)} V</td>
                        <td>${item.r} Ω</td>
                        <td style="color: var(--primary); font-weight: 800;">${item.i.toFixed(2)} A</td>
                    </tr>
                `).join('');
            }

            /* ----------------------------------------------------------------------
               8. KUIS INTERAKTIF (5 SOAL PILIHAN GANDA)
               ---------------------------------------------------------------------- */
            const quizData = [
                {
                    question: 'Sebuah lampu memiliki hambatan 15 Ω dan dihubungkan dengan sumber tegangan baterai 9 Volt. Berapakah kuat arus listrik yang mengalir melalui lampu tersebut?',
                    options: ['0,4 A', '0,6 A', '1,5 A', '6,0 A'],
                    correctIndex: 1,
                    explanation: 'Menggunakan rumus Hukum Ohm: I = V / R = 9 Volt / 15 Ω = 0,6 Ampere.'
                },
                {
                    question: 'Jika tegangan listrik pada suatu rangkaian diperbesar menjadi dua kali semula sedangkan nilai hambatannya dibuat tetap, apa yang terjadi pada kuat arus listriknya?',
                    options: [
                        'Menjadi setengah kali semula',
                        'Tetap tidak berubah',
                        'Menjadi dua kali lebih besar dari semula',
                        'Menjadi empat kali lebih besar'
                    ],
                    correctIndex: 2,
                    explanation: 'Sesuai Hukum Ohm, kuat arus (I) berbanding lurus dengan tegangan (V) pada hambatan tetap. Jika V menjadi 2 kali lipat, maka I juga menjadi 2 kali lipat.'
                },
                {
                    question: 'Pada percobaan Hukum Ohm dengan sumber tegangan tetap 12 V, siswa mengganti resistor 10 Ω menjadi resistor 40 Ω. Kesimpulan yang tepat adalah...',
                    options: [
                        'Kuat arus mengecil dari 1,2 A menjadi 0,3 A',
                        'Kuat arus membesar dari 0,3 A menjadi 1,2 A',
                        'Kuat arus tetap sebesar 1,2 A',
                        'Lampu akan menyala jauh lebih terang'
                    ],
                    correctIndex: 0,
                    explanation: 'Kuat arus berbanding terbalik dengan hambatan (I = V / R). Saat R = 10 Ω, I = 12/10 = 1,2 A. Saat R diperbesar menjadi 40 Ω, I mengecil menjadi 12/40 = 0,3 A.'
                },
                {
                    question: 'Bentuk grafik hubungan antara tegangan listrik (V pada sumbu X) dan kuat arus listrik (I pada sumbu Y) untuk suatu penghantar berhambatan tetap adalah...',
                    options: [
                        'Garis melengkung ke bawah',
                        'Garis lurus mendatar sejajar sumbu X',
                        'Garis lurus miring ke atas melewati titik asal (0,0)',
                        'Garis vertikal tegak lurus sumbu X'
                    ],
                    correctIndex: 2,
                    explanation: 'Karena I berbanding lurus dengan V (I = V/R), grafik V terhadap I pada hambatan konstan membentuk garis lurus linear yang naik dari titik pusat koordinat (0,0).'
                },
                {
                    question: 'Sebuah setrika listrik dialiri arus sebesar 2 Ampere ketika dihubungkan pada tegangan 220 Volt. Berapakah nilai hambatan elemen pemanas setrika tersebut?',
                    options: ['110 Ω', '220 Ω', '440 Ω', '0,009 Ω'],
                    correctIndex: 0,
                    explanation: 'Dari rumus V = I × R, diperoleh R = V / I = 220 Volt / 2 Ampere = 110 Ω.'
                }
            ];

            let currentQuestionIdx = 0;
            let quizScore = 0;
            let questionAnswered = false;

            const quizActiveScreen = document.getElementById('quizActiveScreen');
            const quizScoreScreen = document.getElementById('quizScoreScreen');
            const questionCounter = document.getElementById('questionCounter');
            const currentScoreBadge = document.getElementById('currentScoreBadge');
            const quizProgressFill = document.getElementById('quizProgressFill');
            const questionText = document.getElementById('questionText');
            const optionsList = document.getElementById('optionsList');
            const quizFeedback = document.getElementById('quizFeedback');
            const nextQuestionBtn = document.getElementById('nextQuestionBtn');
            const finalScoreText = document.getElementById('finalScoreText');
            const scorePredicate = document.getElementById('scorePredicate');
            const scoreSummaryText = document.getElementById('scoreSummaryText');
            const restartQuizBtn = document.getElementById('restartQuizBtn');

            function loadQuizQuestion() {
                questionAnswered = false;
                const q = quizData[currentQuestionIdx];

                questionCounter.textContent = `Soal ${currentQuestionIdx + 1} dari ${quizData.length}`;
                currentScoreBadge.textContent = `Skor: ${quizScore}`;
                quizProgressFill.style.width = `${((currentQuestionIdx + 1) / quizData.length) * 100}%`;
                questionText.textContent = q.question;

                quizFeedback.className = 'feedback-box';
                quizFeedback.innerHTML = '';
                nextQuestionBtn.style.display = 'none';
                nextQuestionBtn.textContent = currentQuestionIdx === quizData.length - 1
                    ? 'Lihat Hasil Akhir'
                    : 'Soal Berikutnya';

                const letters = ['A', 'B', 'C', 'D'];
                optionsList.innerHTML = q.options.map((opt, idx) => `
                    <button type="button" class="option-btn" data-index="${idx}">
                        <span class="option-letter">${letters[idx]}</span>
                        <span>${opt}</span>
                    </button>
                `).join('');

                optionsList.querySelectorAll('.option-btn').forEach((btn) => {
                    btn.addEventListener('click', () => handleOptionSelect(parseInt(btn.dataset.index, 10)));
                });
            }

            function handleOptionSelect(selectedIdx) {
                if (questionAnswered) return;
                questionAnswered = true;

                const q = quizData[currentQuestionIdx];
                const buttons = optionsList.querySelectorAll('.option-btn');
                const isCorrect = selectedIdx === q.correctIndex;

                buttons.forEach((btn, idx) => {
                    btn.disabled = true;
                    if (idx === q.correctIndex) {
                        btn.classList.add('correct');
                    } else if (idx === selectedIdx && !isCorrect) {
                        btn.classList.add('wrong');
                    }
                });

                if (isCorrect) {
                    quizScore += 20;
                    currentScoreBadge.textContent = `Skor: ${quizScore}`;
                    quizFeedback.className = 'feedback-box show correct';
                    quizFeedback.innerHTML = `<strong>✅ Jawaban Tepat!</strong> ${q.explanation}`;
                } else {
                    quizFeedback.className = 'feedback-box show wrong';
                    quizFeedback.innerHTML = `<strong>❌ Kurang Tepat.</strong> ${q.explanation}`;
                }

                nextQuestionBtn.style.display = 'inline-flex';
            }

            nextQuestionBtn.addEventListener('click', () => {
                if (currentQuestionIdx < quizData.length - 1) {
                    currentQuestionIdx++;
                    loadQuizQuestion();
                } else {
                    showQuizResult();
                }
            });

            function showQuizResult() {
                quizActiveScreen.style.display = 'none';
                quizScoreScreen.style.display = 'block';
                finalScoreText.textContent = quizScore;

                const correctCount = quizScore / 20;
                if (quizScore === 100) {
                    scorePredicate.textContent = 'Sempurna! Kamu Menguasai Hukum Ohm!';
                } else if (quizScore >= 60) {
                    scorePredicate.textContent = 'Bagus Sekali! Terus Berlatih!';
                } else {
                    scorePredicate.textContent = 'Ayo Coba Lagi di Lab Maya!';
                }

                scoreSummaryText.textContent = `Kamu berhasil menjawab benar ${correctCount} dari ${quizData.length} soal evaluasi Hukum Ohm.`;
            }

            restartQuizBtn.addEventListener('click', () => {
                currentQuestionIdx = 0;
                quizScore = 0;
                quizScoreScreen.style.display = 'none';
                quizActiveScreen.style.display = 'block';
                loadQuizQuestion();
            });

            /* ----------------------------------------------------------------------
               9. INISIALISASI AWAL SAAT HALAMAN DIMUAT
               ---------------------------------------------------------------------- */
            window.addEventListener('resize', resizeChartCanvas);

            initParticles();
            updateSimulation();
            resizeChartCanvas();
            loadQuizQuestion();
            requestAnimationFrame(animateCircuit);
        })();
    </script>
</body>
</html>
