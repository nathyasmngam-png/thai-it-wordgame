<!DOCTYPE html>
<html lang="th">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>เกมต่อคำศัพท์คอมพิวเตอร์ภาษาไทย (1 VS 1 Mode)</title>
    <style>
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            text-align: center;
            background: #0f172a;
            color: #f8fafc;
            padding: 20px;
        }

        .container {
            max-width: 600px;
            margin: auto;
            background: #1e293b;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.5);
        }

        input,
        button {
            padding: 12px;
            margin: 8px;
            border-radius: 6px;
            border: none;
            font-size: 16px;
        }

        input {
            background: #334155;
            color: white;
            width: 60%;
        }

        button {
            background: #3b82f6;
            color: white;
            cursor: pointer;
            font-weight: bold;
        }

        button:hover {
            background: #2563eb;
        }

        .hidden {
            display: none;
        }

        #word-history {
            height: 200px;
            overflow-y: auto;
            background: #0f172a;
            padding: 10px;
            border-radius: 8px;
            text-align: left;
            margin: 15px 0;
            border: 1px solid #475569;
        }

        .status-box {
            background: #1e293b;
            padding: 10px;
            border-radius: 8px;
            margin: 10px 0;
            border-left: 5px solid #eab308;
        }

        #timer {
            font-size: 32px;
            color: #ef4444;
            font-weight: bold;
        }

        .badge {
            background: #10b981;
            padding: 3px 8px;
            border-radius: 4px;
            font-size: 12px;
        }

        .score-board {
            display: flex;
            justify-content: space-around;
            background: #334155;
            padding: 10px;
            border-radius: 8px;
            margin-bottom: 10px;
            font-weight: bold;
        }
    </style>
</head>

<body>

    <div class="container">
        <h1>💻 เกมต่อคำคอมพิวเตอร์ IT ภาษาไทย (1 VS 1)</h1>
        <p>กติกา: พิมพ์คำศัพท์ไอทีภาษาไทย ตัวแรกต้องตรงกับพยัญชนะท้ายของคำก่อนหน้า! ใครถึง <b>50 คะแนน</b> ก่อนชนะ!</p>
        <hr style="border-color: #334155;">

        <div id="lobby-screen">
            <h3>เข้าสู่ระบบ</h3>
            <input type="text" id="username" placeholder="ใส่ชื่อของคุณ"><br>
            <input type="text" id="room-input" placeholder="ใส่รหัสห้อง (เช่น ROOM99)"><br>
            <button onclick="joinRoom()">เข้าห้อง / สร้างห้อง</button>
        </div>

        <div id="waiting-screen" class="hidden">
            <h3>รหัสห้อง: <span id="display-room" style="color:#3b82f6;"></span></h3>
            <p>รายชื่อผู้เล่นในห้อง (<span id="player-count">0</span>/2 คน):</p>
            <div id="player-list" style="font-weight: bold; margin-bottom: 15px;"></div>
            <p style="color: #94a3b8;">เมื่อครบ 2 คน ระบบจะเริ่มการแข่งขันทันที!</p>
        </div>

        <div id="game-screen" class="hidden">
            <div class="status-box">
                <h3 id="match-title">⚔️ การแข่งขันเดือด 1 VS 1</h3>
                <p id="versus-text">ผู้เล่น A VS ผู้เล่น B</p>
                <div class="score-board">
                    <div>คะแนน <span id="p1-name">P1</span>: <span id="p1-score" style="color:#10b981;">0</span> / 50
                    </div>
                    <div>คะแนน <span id="p2-name">P2</span>: <span id="p2-score" style="color:#10b981;">0</span> / 50
                    </div>
                </div>
                <p>ตาของ: <span id="current-turn" style="color:#10b981; font-weight:bold;">-</span></p>
            </div>

            <div id="timer">10</div>

            <h2 style="color: #eab308;">คำล่าสุด: <span id="last-word">-</span></h2>
            <p style="color: #94a3b8;">พยัญชนะที่ต้องใช้ต่อ: <span id="required-char"
                    style="color:#ef4444; font-weight:bold; font-size: 20px;">-</span></p>

            <div id="word-history"></div>

            <div id="action-area">
                <input type="text" id="word-input" placeholder="พิมพ์คำศัพท์คอมพิวเตอร์ภาษาไทย...">
                <button onclick="submitWord()">ส่งคำศัพท์</button>
            </div>
        </div>
    </div>

    <script type="module">
        import { initializeApp } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-app.js";
        import { getFirestore, doc, setDoc, getDoc, onSnapshot, collection, addDoc, query, orderBy } from "https://www.gstatic.com/firebasejs/10.12.2/firebase-firestore.js";

        // คีย์ Firebase ของคุณ
        const firebaseConfig = {
            apiKey: "AIzaSyDQWMlGCgRPErnGQyEFZIKH2KRVbeN81_Q",
            authDomain: "computer-word-game-8b494.firebaseapp.com",
            projectId: "computer-word-game-8b494",
            storageBucket: "computer-word-game-8b494.firebasestorage.app",
            messagingSenderId: "187527876541",
            appId: "1:187527876541:web:51cc1fdd38772456740cd4",
            measurementId: "G-W4VLHQHCZW"
        };

        const app = initializeApp(firebaseConfig);
        const db = getFirestore(app);

        let myName = "";
        let currentRoomId = "";
        let roomState = {};
        let timerInterval = null;

        // คลังคำศัพท์คอมพิวเตอร์ภาษาไทยเบื้องต้นสำหรับใช้ตรวจสอบความถูกต้อง
        const validComputerWords = [
            "คอมพิวเตอร์", "คีย์บอร์ด", "เมาส์", "เมนบอร์ด", "อินเทอร์เน็ต", "เว็บไซต์", "ซอฟต์แวร์", "ฮาร์ดแวร์",
            "หน้าจอ", "พรินเตอร์", "สแกนเนอร์", "เราเตอร์", "โมเด็ม", "เครือข่าย", "ข้อมูล", "ระบบปฏิบัติการ",
            "โปรแกรม", "แอปพลิเคชัน", "เบราว์เซอร์", "เซิร์ฟเวอร์", "คลาวด์", "ดาต้าเบส", "ฐานข้อมูล", "หน่วยความจำ",
            "แรม", "รอม", "ฮาร์ดดิสก์", "ไดรฟ์", "เซนเซอร์", "อัลกอริทึม", "โค้ดดิ้ง", "โปรแกรมเมอร์", "กราฟิก",
            "แฮกเกอร์", "ไวรัส", "มัลแวร์", "ไฟร์วอลล์", "พิกเซล", "บิต", "ไบต์", "ดิจิทัล", "อนาล็อก", "ปัญญาประดิษฐ์",
            "เทคโนโลยี", "สารสนเทศ", "สมาร์ตโฟน", "แท็บเล็ต", "โน้ตบุ๊ก", "แล็ปท็อป", "วินโดวส์", "แอนดรอยด์", "ไอโอเอส",
            "ยูทูบ", "เฟซบุ๊ก", "ไลน์", "กูเกิล", "อีเมล", "แชต", "ดาวน์โหลด", "อัปโหลด", "ลิงก์", "พาสเวิร์ด", "รหัสผ่าน"
        ];

        // ฟังก์ชันหาพยัญชนะไทยตัวสุดท้าย (ตัดสระ วรรณยุกต์ และตัวการันต์ออกเพื่อให้เล่นง่ายขึ้น)
        function getLastThaiChar(word) {
            const cleanWord = word.replace(/[ะาำิีึืุูเแโใไๅ็่้๊๋์ํตร]/g, ''); // ตัดสระ วรรณยุกต์ และตัวการันต์ออกบางส่วน
            if (cleanWord.length > 0) {
                return cleanWord.charAt(cleanWord.length - 1);
            }
            return word.charAt(word.length - 1);
        }

        // 1. ระบบเข้าห้อง / สร้างห้อง
        window.joinRoom = async () => {
            myName = document.getElementById("username").value.trim();
            currentRoomId = document.getElementById("room-input").value.trim().toUpperCase();

            if (!myName || !currentRoomId) {
                alert("กรุณากรอกชื่อและรหัสห้องค่ะ");
                return;
            }

            const roomRef = doc(db, "rooms", currentRoomId);
            const roomSnap = await getDoc(roomRef);

            if (!roomSnap.exists()) {
                await setDoc(roomRef, {
                    roomCode: currentRoomId,
                    status: "waiting",
                    players: [myName],
                    currentWord: "คอมพิวเตอร์",
                    timer: 10,
                    scores: { [myName]: 0 }
                });
            } else {
                const data = roomSnap.data();
                if (data.players.includes(myName)) {
                    // กรณีชื่อเดิมหลุดแล้วเข้าใหม่
                } else if (data.players.length >= 2) {
                    alert("ห้องนี้เต็มแล้วจ้า! (จำกัดโหมด 2 คน)");
                    return;
                } else {
                    let updatedPlayers = [...data.players, myName];
                    let updatedScores = { ...data.scores, [myName]: 0 };
                    await setDoc(roomRef, { players: updatedPlayers, scores: updatedScores }, { merge: true });

                    if (updatedPlayers.length === 2) {
                        await setDoc(roomRef, {
                            status: "playing",
                            player1: updatedPlayers[0],
                            player2: updatedPlayers[1],
                            currentTurn: updatedPlayers[0],
                            timer: 10
                        }, { merge: true });
                        startCountdownTrigger();
                    }
                }
            }

            document.getElementById("lobby-screen").classList.add("hidden");
            document.getElementById("waiting-screen").classList.remove("hidden");
            document.getElementById("display-room").innerText = currentRoomId;

            listenToRoom();
            listenToWords();
        };

        // 2. ดึงข้อมูลสถานะในห้องแบบ Real-time
        function listenToRoom() {
            onSnapshot(doc(db, "rooms", currentRoomId), (snapshot) => {
                if (!snapshot.exists()) return;
                roomState = snapshot.data();

                document.getElementById("player-count").innerText = roomState.players.length;
                document.getElementById("player-list").innerHTML = roomState.players.map(p => `<div>👤 ${p} ${p === myName ? '<span class="badge">คุณ</span>' : ''}</div>`).join('');

                if (roomState.status !== "waiting") {
                    document.getElementById("waiting-screen").classList.add("hidden");
                    document.getElementById("game-screen").classList.remove("hidden");

                    document.getElementById("last-word").innerText = roomState.currentWord;
                    document.getElementById("required-char").innerText = getLastThaiChar(roomState.currentWord);
                    document.getElementById("current-turn").innerText = roomState.currentTurn;
                    document.getElementById("timer").innerText = roomState.timer;

                    // อัปเดตบอร์ดคะแนนสด
                    if (roomState.player1 && roomState.player2) {
                        document.getElementById("p1-name").innerText = roomState.player1;
                        document.getElementById("p1-score").innerText = roomState.scores[roomState.player1] || 0;
                        document.getElementById("p2-name").innerText = roomState.player2;
                        document.getElementById("p2-score").innerText = roomState.scores[roomState.player2] || 0;
                    }

                    if (roomState.status === "playing") {
                        document.getElementById("versus-text").innerText = `${roomState.player1} VS ${roomState.player2}`;
                    } else if (roomState.status === "finished") {
                        document.getElementById("match-title").innerText = "🎉 จบการแข่งขัน!";
                        document.getElementById("versus-text").innerText = `ผู้ชนะคือ: ${roomState.finalWinner}`;
                        document.getElementById("action-area").innerHTML = `<h3>🏆 แชมป์ทำคะแนนถึงเป้าหมายคือ ${roomState.finalWinner}!</h3>`;
                        clearInterval(timerInterval);
                    }

                    if (roomState.currentTurn === myName && roomState.status !== "finished") {
                        document.getElementById("word-input").disabled = false;
                    } else {
                        document.getElementById("word-input").disabled = true;
                    }
                }
            });
        }

        // 3. ดึงประวัติคำศัพท์แบบเรียลไทม์
        function listenToWords() {
            const q = query(collection(db, "rooms", currentRoomId, "words"), orderBy("time", "asc"));
            onSnapshot(q, (snapshot) => {
                let html = "";
                snapshot.forEach((doc) => {
                    const data = doc.data();
                    html += `<p style="margin:5px 0;"><b>${data.player}:</b> <span style="color:#3b82f6;">${data.word}</span> <span style="color:#10b981;">(+1 คะแนน)</span></p>`;
                });
                const box = document.getElementById("word-history");
                box.innerHTML = html;
                box.scrollTop = box.scrollHeight;
            });
        }

        // 4. ระบบส่งคำศัพท์ + ตรวจสอบกฎคำศัพท์และความหมาย
        window.submitWord = async () => {
            let inputWord = document.getElementById("word-input").value.trim();
            if (!inputWord) return;

            // ตรวจสอบว่าคำศัพท์อยู่ในคลังข้อมูลไอทีหรือไม่ (ป้องกันคำไม่มีความหมาย)
            if (!validComputerWords.includes(inputWord)) {
                alert(`❌ คำว่า "${inputWord}" ไม่ใช่คำศัพท์คอมพิวเตอร์ในระบบ หรือไม่มีความหมายทางไอที จะไม่ได้คะแนน กรุณาพิมพ์คำใหม่ค่ะ!`);
                return;
            }

            let lastWord = roomState.currentWord;
            let lastChar = getLastThaiChar(lastWord);
            let firstChar = inputWord.charAt(0);

            if (lastChar !== firstChar) {
                alert(`❌ คำนี้ขึ้นต้นด้วย "${firstChar}" ไม่ถูกจ้า! ต้องขึ้นต้นด้วยพยัญชนะ "${lastChar}" (ตัวท้ายของคำว่า ${lastWord})`);
                return;
            }

            // คำนวณคะแนนใหม่ (+1 คะแนน)
            let currentScore = roomState.scores[myName] || 0;
            let newScore = currentScore + 1;
            let updatedScores = { ...roomState.scores, [myName]: newScore };

            let nextTurn = (roomState.currentTurn === roomState.player1) ? roomState.player2 : roomState.player1;

            // บันทึกลงประวัติคำศัพท์
            await addDoc(collection(db, "rooms", currentRoomId, "words"), {
                player: myName,
                word: inputWord,
                time: Date.now()
            });

            // ตรวจสอบเงื่อนไขการชนะ (ใครได้ 50 คะแนนก่อนชนะ)
            if (newScore >= 50) {
                await setDoc(doc(db, "rooms", currentRoomId), {
                    currentWord: inputWord,
                    status: "finished",
                    finalWinner: myName,
                    scores: updatedScores
                }, { merge: true });
                alert(`🎉 ยินดีด้วยค่ะ! ${myName} สะสมคะแนนครบ 50 คะแนน คว้าชัยชนะไปครอง!`);
            } else {
                await setDoc(doc(db, "rooms", currentRoomId), {
                    currentWord: inputWord,
                    currentTurn: nextTurn,
                    timer: 10,
                    scores: updatedScores
                }, { merge: true });
            }

            document.getElementById("word-input").value = "";
        };

        // 5. ระบบนับเวลาถอยหลัง 10 วินาที
        function startCountdownTrigger() {
            if (timerInterval) clearInterval(timerInterval);

            timerInterval = setInterval(async () => {
                if (roomState.players && roomState.players[0] === myName && roomState.status === "playing") {
                    let newTimer = roomState.timer - 1;

                    if (newTimer <= 0) {
                        let loser = roomState.currentTurn;
                        let winner = (loser === roomState.player1) ? roomState.player2 : roomState.player1;

                        alert(`⏰ หมดเวลา! ${loser} คิดคำไม่ออก ${winner} เป็นฝ่ายชนะในเกมนี้!`);

                        await setDoc(doc(db, "rooms", currentRoomId), {
                            status: "finished",
                            finalWinner: winner
                        }, { merge: true });
                    } else {
                        await setDoc(doc(db, "rooms", currentRoomId), { timer: newTimer }, { merge: true });
                    }
                }
            }, 1000);
        }
    </script>

</body>

</html>
