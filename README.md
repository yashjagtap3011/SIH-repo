<!DOCTYPE html>
<html lang="mr">
<head>
    <meta charset="UTF-8">
    <title>Small Loading Icon</title>
    <style>
        .loader-container {
            width: 50px; height: 50px; /* Small size */
            position: relative; display: inline-block;
        }
        .running-icon {
            width: 24px; height: 24px; margin: 13px;
            background: #007bff; /* GitHub blue-ish */
            border-radius: 50% 50% 50% 0;
            position: relative;
            transform: rotate(-40deg);
            animation: run 0.8s linear infinite, jump 4.5s ease-in-out infinite;
        }
        .running-icon::before {
            content: ''; position: absolute;
            width: 100%; height: 100%;
            background: inherit;
            border-radius: 50% 50% 50% 0;
            top: 110%; left: -25%; transform: rotate(-40deg);
            animation: run 0.8s linear infinite reverse;
        }
        .running-icon::after {
            content: ''; position: absolute;
            width: 12px; height: 4px; /* Timeline bar */
            background: #007bff;
            border-radius: 2px;
            position: absolute; bottom: -6px; left: 50%;
            transform: translateX(-50%);
            animation: timeline 4.5s ease-in-out infinite;
        }
        @keyframes run {
            to { transform: rotate(320deg); }
        }
        @keyframes jump {
            0%, 100% { transform: rotate(-40deg) translateY(0); opacity: 1; }
            50% { transform: rotate(-40deg) translateY(-20px); opacity: 0.7; }
        }
        @keyframes timeline {
            0% { width: 0; left: 0; }
            50% { width: 40px; left: 5px; }
            100% { width: 0; left: 50%; }
        }
    </style>
</head>
<body>
    <div class="loader-container">
        <div class="running-icon"></div>
    </div>
</body>
</html>
