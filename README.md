#<!DOCTYPE html>
<html>
<head>
    <title>Important Document</title>
    <style>
        body {
            background-color: black;
            color: #00ff00;
            font-family: monospace;
            padding: 20px;
        }

        #terminal {
            white-space: pre-wrap;
            font-size: 18px;
        }

        .cursor {
            display: inline-block;
            width: 10px;
            background-color: #00ff00;
            animation: blink 1s infinite;
        }

        @keyframes blink {
            0% { background-color: #00ff00; }
            50% { background-color: transparent; }
            100% { background-color: #00ff00; }
        }

        #finalMessage {
            color: red;
            font-size: 28px;
            margin-top: 20px;
            display: none;
        }

        #joke {
            color: white;
            font-size: 18px;
            display: none;
        }
    </style>
</head>
<body>

<div id="terminal"></div><span class="cursor"></span>

<div id="finalMessage">YOU'VE BEEN HACKED</div>
<div id="joke">Relax 😄 This is just a harmless prank!</div>

<script>
    const text = `
Connecting to remote server...
Access granted.
Bypassing firewall...
Injecting payload...
Downloading private data...
Installing backdoor...
`;

    let i = 0;
    const speed = 40;
    const terminal = document.getElementById("terminal");

    function typeWriter() {
        if (i < text.length) {
            terminal.innerHTML += text.charAt(i);
            i++;
            setTimeout(typeWriter, speed);
        } else {
            document.getElementById("finalMessage").style.display = "block";
            setTimeout(() => {
                document.getElementById("joke").style.display = "block";
            }, 2000);
        }
    }

    setTimeout(typeWriter, 1000);
</script>

</body>
</html>
 Tryiton
