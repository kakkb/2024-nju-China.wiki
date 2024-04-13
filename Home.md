# <!DOCTYPE html>
<html lang="zh">
<head>
    <meta charset="UTF-8">
    <title>NJU-China实验中心</title>
    <link rel="stylesheet" href="assets/css/style.css">
</head>
<body>
    <header>
        <h1>welcome</h1>
        <nav>
            <ul>
                <li><a href="index.html">首页</a></li>
                <li><a href="wet-lab.html">湿实验介绍</a></li>
                <li><a href="dry-lab.html">干实验介绍</a></li>
                <li><a href="team.html">团队介绍</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <section>
            <h2>实验室简介</h2>
            <p>我们的实验室专注于...（具体内容）。</p>
        </section>
        <section>
            <h2>最新动态</h2>
            <p>最近的研究成果或活动...（具体内容）。</p>
        </section>
    </main>
    <footer>
        <p>版权所有 © NJU-China</p>
    </footer>
    <script src="assets/js/script.js"></script>
</body>
</html>
body {
    font-family: Arial, sans-serif;
}
header, footer {
    background-color: #f8f9fa;
    padding: 10px 20px;
    text-align: center;
}
nav ul {
    list-style-type: none;
    padding: 0;
}
nav ul li {
    display: inline;
    margin-right: 10px;
}
nav ul li a {
    text-decoration: none;
    color: #007bff;
}
document.addEventListener('DOMContentLoaded', function() {
    alert("欢迎访问我们的实验室网站!");
});