<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Blog | 探索与记录</title>
    <style>
        /* --- 全局变量与重置 --- */
        :root {
            --bg-color: #0a0a0f;
            --card-bg: rgba(255, 255, 255, 0.03);
            --card-border: rgba(255, 255, 255, 0.08);
            --primary: #00f2ff;
            --secondary: #bd00ff;
            --text-main: #ffffff;
            --text-sub: #a0a0b0;
            --glow: 0 0 20px rgba(0, 242, 255, 0.3);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; }
        
        body {
            background-color: var(--bg-color);
            color: var(--text-main);
            font-family: 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
            overflow-x: hidden;
            line-height: 1.6;
        }

        a { text-decoration: none; color: inherit; transition: all 0.3s ease; }
        ul { list-style: none; }

        /* --- 动态粒子背景 Canvas --- */
        #canvas-bg {
            position: fixed;
            top: 0; left: 0;
            width: 100%; height: 100%;
            z-index: -1;
            opacity: 0.6;
        }

        /* --- 导航栏 (玻璃拟态) --- */
        nav {
            position: fixed;
            top: 0; width: 100%;
            padding: 20px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            backdrop-filter: blur(15px);
            background: rgba(10, 10, 15, 0.7);
            border-bottom: 1px solid var(--card-border);
            z-index: 100;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            letter-spacing: -1px;
        }

        .nav-links { display: flex; gap: 30px; }
        .nav-links a {
            font-size: 0.9rem;
            color: var(--text-sub);
            position: relative;
        }
        .nav-links a:hover { color: var(--primary); }
        .nav-links a::after {
            content: ''; position: absolute; bottom: -5px; left: 0;
            width: 0; height: 2px;
            background: var(--primary);
            transition: width 0.3s ease;
        }
        .nav-links a:hover::after { width: 100%; }

        /* --- Hero 区域 --- */
        .hero {
            height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 0 20px;
            position: relative;
        }

        .hero h1 {
            font-size: clamp(3rem, 8vw, 6rem);
            font-weight: 900;
            line-height: 1.1;
            margin-bottom: 20px;
            animation: fadeInUp 1s ease forwards;
            opacity: 0;
            transform: translateY(30px);
        }

        .hero h1 span {
            display: inline-block;
            background: linear-gradient(135deg, var(--primary) 0%, var(--secondary) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            filter: drop-shadow(0 0 30px rgba(0, 242, 255, 0.4));
        }

        .hero p {
            font-size: 1.2rem;
            color: var(--text-sub);
            max-width: 600px;
            margin-bottom: 40px;
            animation: fadeInUp 1s ease 0.3s forwards;
            opacity: 0;
            transform: translateY(30px);
        }

        .cta-btn {
            padding: 15px 40px;
            border: 1px solid var(--primary);
            color: var(--primary);
            font-weight: 600;
            border-radius: 50px;
            position: relative;
            overflow: hidden;
            animation: fadeInUp 1s ease 0.6s forwards;
            opacity: 0;
            transform: translateY(30px);
        }

        .cta-btn::before {
            content: ''; position: absolute; top: 0; left: -100%;
            width: 100%; height: 100%;
            background: linear-gradient(90deg, transparent, rgba(0,242,255,0.2), transparent);
            transition: left 0.5s ease;
        }
        .cta-btn:hover::before { left: 100%; }
        .cta-btn:hover {
            background: var(--primary);
            color: var(--bg-color);
            box-shadow: var(--glow);
        }

        /* --- 文章网格 --- */
        .section-title {
            text-align: center;
            font-size: 2rem;
            margin: 100px 0 60px;
            position: relative;
        }
        .section-title::after {
            content: ''; display: block; width: 60px; height: 3px;
            background: var(--secondary);
            margin: 15px auto 0;
            border-radius: 2px;
        }

        .grid-container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px 100px;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
            gap: 30px;
        }

        .card {
            background: var(--card-bg);
            border: 1px solid var(--card-border);
            border-radius: 16px;
            padding: 30px;
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            position: relative;
            overflow: hidden;
            cursor: pointer;
        }

        .card::before {
            content: ''; position: absolute; top: 0; left: 0;
            width: 100%; height: 3px;
            background: linear-gradient(90deg, var(--primary), var(--secondary));
            transform: scaleX(0);
            transform-origin: left;
            transition: transform 0.4s ease;
        }

        .card:hover {
            transform: translateY(-10px);
            border-color: rgba(0, 242, 255, 0.3);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }
        .card:hover::before { transform: scaleX(1); }

        .card-tag {
            display: inline-block;
            font-size: 0.75rem;
            color: var(--primary);
            border: 1px solid rgba(0, 242, 255, 0.3);
            padding: 4px 12px;
            border-radius: 20px;
            margin-bottom: 15px;
        }

        .card h3 { font-size: 1.4rem; margin-bottom: 12px; }
        .card p { color: var(--text-sub); font-size: 0.95rem; margin-bottom: 20px; }
        .card-meta { font-size: 0.8rem; color: rgba(255,255,255,0.3); }

        /* --- 页脚 --- */
        footer {
            text-align: center;
            padding: 40px;
            border-top: 1px solid var(--card-border);
            color: var(--text-sub);
            font-size: 0.85rem;
        }

        /* --- 动画关键帧 --- */
        @keyframes fadeInUp {
            to { opacity: 1; transform: translateY(0); }
        }

        /* --- 响应式 --- */
        @media (max-width: 768px) {
            .nav-links { display: none; }
            .hero h1 { font-size: 2.5rem; }
        }
    </style>
</head>
<body>

    <!-- 动态背景 -->
    <canvas id="canvas-bg"></canvas>

    <!-- 导航栏 -->
    <nav>
        <div class="logo">CYBER.BLOG</div>
        <ul class="nav-links">
            <li><a href="#">首页</a></li>
            <li><a href="#">技术笔记</a></li>
            <li><a href="#">生活随笔</a></li>
            <li><a href="#">关于我</a></li>
        </ul>
    </nav>

    <!-- Hero 主视觉 -->
    <section class="hero">
        <h1>思考 · 创造 · <span>记录</span></h1>
        <p>欢迎来到我的数字花园。这里记录着代码世界的探索、技术架构的思考，以及生活中的灵感碎片。</p>
        <a href="#posts" class="cta-btn">开始阅读 →</a>
    </section>

    <!-- 最新文章列表 -->
    <h2 class="section-title" id="posts">最新文章</h2>
    <div class="grid-container">
        <!-- 文章卡片 1 -->
        <article class="card">
            <span class="card-tag">前端工程</span>
            <h3>构建下一代 Web 交互体验</h3>
            <p>探讨 WebGL、WebGPU 与现代浏览器 API 如何重塑用户界面，附实战性能优化指南。</p>
            <div class="card-meta">2026-11-28 · 阅读 8 min</div>
        </article>

        <!-- 文章卡片 2 -->
        <article class="card">
            <span class="card-tag">AI 应用</span>
            <h3>本地部署 LLM 完全指南</h3>
            <p>从模型量化到推理加速，手把手教你在消费级显卡上流畅运行大语言模型。</p>
            <div class="card-meta">2026-11-20 · 阅读 12 min</div>
        </article>

        <!-- 文章卡片 3 -->
        <article class="card">
            <span class="card-tag">系统设计</span>
            <h3>高并发架构的取舍之道</h3>
            <p>没有银弹：从真实生产事故出发，反思微服务拆分、缓存策略与数据一致性的平衡。</p>
            <div class="card-meta">2026-11-15 · 阅读 10 min</div>
        </article>

        <!-- 文章卡片 4 -->
        <article class="card">
            <span class="card-tag">生活随笔</span>
            <h3>程序员的极简主义实践</h3>
            <p>当代码追求简洁时，生活亦然。分享我的数字断舍离清单与专注力管理方法。</p>
            <div class="card-meta">2026-11-08 · 阅读 5 min</div>
        </article>

        <!-- 文章卡片 5 -->
        <article class="card">
            <span class="card-tag">开源项目</span>
            <h3>我的第一个千星仓库复盘</h3>
            <p>从 0 到 1000 Star 的过程中，我学到了哪些关于文档、社区运营与技术选型的事。</p>
            <div class="card-meta">2026-10-30 · 阅读 7 min</div>
        </article>

        <!-- 文章卡片 6 -->
        <article class="card">
            <span class="card-tag">工具推荐</span>
            <h3>2026 年开发者效率工具箱</h3>
            <p>精选 10 款被低估的 CLI 工具与 VS Code 插件，让你的编码体验提升一个维度。</p>
            <div class="card-meta">2026-10-22 · 阅读 6 min</div>
        </article>
    </div>

    <!-- 页脚 -->
    <footer>
        <p>© 2026 CYBER.BLOG | Built with ❤️ & Pure HTML/CSS/JS</p>
    </footer>

    <!-- 粒子背景脚本 -->
    <script>
        const canvas = document.getElementById('canvas-bg');
        const ctx = canvas.getContext('2d');
        let particles = [];
        let mouse = { x: null, y: null };

        function resize() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }
        window.addEventListener('resize', resize);
        resize();

        window.addEventListener('mousemove', (e) => {
            mouse.x = e.x;
            mouse.y = e.y;
        });

        class Particle {
            constructor() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.size = Math.random() * 2 + 0.5;
                this.speedX = (Math.random() - 0.5) * 0.5;
                this.speedY = (Math.random() - 0.5) * 0.5;
                this.color = Math.random() > 0.5 ? '#00f2ff' : '#bd00ff';
            }
            update() {
                this.x += this.speedX;
                this.y += this.speedY;
                if (this.x > canvas.width || this.x < 0) this.speedX *= -1;
                if (this.y > canvas.height || this.y < 0) this.speedY *= -1;

                // 鼠标交互
                if (mouse.x !== null) {
                    const dx = mouse.x - this.x;
                    const dy = mouse.y - this.y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    if (dist < 150) {
                        this.x -= dx * 0.01;
                        this.y -= dy * 0.01;
                    }
                }
            }
            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.size, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.fill();
            }
        }

        function initParticles() {
            particles = [];
            const count = Math.min(Math.floor((canvas.width * canvas.height) / 12000), 150);
            for (let i = 0; i < count; i++) particles.push(new Particle());
        }

        function connectParticles() {
            for (let a = 0; a < particles.length; a++) {
                for (let b = a + 1; b < particles.length; b++) {
                    const dx = particles[a].x - particles[b].x;
                    const dy = particles[a].y - particles[b].y;
                    const dist = Math.sqrt(dx * dx + dy * dy);
                    if (dist < 120) {
                        ctx.strokeStyle = `rgba(100, 200, 255, ${0.15 * (1 - dist / 120)})`;
                        ctx.lineWidth = 0.5;
                        ctx.beginPath();
                        ctx.moveTo(particles[a].x, particles[a].y);
                        ctx.lineTo(particles[b].x, particles[b].y);
                        ctx.stroke();
                    }
                }
            }
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => { p.update(); p.draw(); });
            connectParticles();
            requestAnimationFrame(animate);
        }

        initParticles();
        animate();
        window.addEventListener('resize', initParticles);
    </script>
</body>
</html>
