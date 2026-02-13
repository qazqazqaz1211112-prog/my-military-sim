<!DOCTYPE html>
<html lang="zh-TW">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>2026 全自動軍事產能模擬器</title>
    <script src="https://unpkg.com/dexie/dist/dexie.js"></script>
    <style>
        :root { --neon: #00ff41; --warn: #fff700; --danger: #ff4444; --bg: #0d0d0d; }
        body { background: var(--bg); color: var(--neon); font-family: 'Segoe UI', monospace; margin: 0; padding: 20px; display: flex; flex-direction: column; height: 100vh; overflow: hidden; }
        h1 { border-bottom: 2px solid var(--neon); padding-bottom: 10px; margin-top: 0; font-size: 1.5rem; text-transform: uppercase; letter-spacing: 2px; }
        .grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); gap: 15px; flex-grow: 1; overflow-y: auto; }
        .card { border: 1px solid #333; padding: 15px; background: rgba(255,255,255,0.02); border-radius: 4px; position: relative; }
        .card h2 { font-size: 1rem; margin-top: 0; color: #aaa; border-left: 3px solid var(--neon); padding-left: 10px; }
        .stat-group { display: flex; justify-content: space-between; margin: 8px 0; font-size: 1.1rem; }
        .val { color: #fff; font-weight: bold; }
        .warn-text { color: var(--danger); font-weight: bold; animation: blink 1s infinite; }
        @keyframes blink { 50% { opacity: 0.3; } }
        
        .btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 8px; margin-top: 10px; }
        button { background: transparent; border: 1px solid var(--neon); color: var(--neon); padding: 8px; cursor: pointer; transition: 0.2s; font-family: inherit; }
        button:hover { background: var(--neon); color: #000; }
        button:disabled { border-color: #444; color: #444; cursor: not-allowed; }
        
        .progress-bg { background: #222; height: 8px; width: 100%; border-radius: 4px; margin: 10px 0; }
        .progress-fill { background: var(--neon); height: 100%; width: 0%; border-radius: 4px; transition: 0.3s; }
        .log { background: #000; border: 1px solid #222; padding: 10px; height: 120px; overflow-y: auto; font-size: 0.85rem; color: #888; margin-top: 15px; }
        .auto-status { position: absolute; top: 15px; right: 15px; font-size: 0.7rem; padding: 2px 6px; border-radius: 10px; border: 1px solid var(--neon); }
    </style>
</head>
<body>

    <h1>[ 國家軍事產能數位孿生系統 ]</h1>

    <div class="grid">
        <div class="card">
            <h2>能源與規模平衡</h2>
            <div class="stat-group">電力餘裕 <span id="v-power" class="val">0 MW</span></div>
            <div class="stat-group">工廠總數 <span id="v-factories" class="val">30</span></div>
            <div class="stat-group">電廠數量 <span id="v-plants" class="val">2</span></div>
            <div class="stat-group">生產效率 <span id="v-eff" class="val">100%</span></div>
            <div class="btn-grid">
                <button onclick="actions.build('plant')">建造電廠</button>
                <button onclick="actions.build('factory')">建造工廠</button>
                <button onclick="actions.scrap('plant')">拆除電廠</button>
                <button onclick="actions.scrap('factory')" style="border-color: var(--danger); color: var(--danger);">拆除工廠(優化)</button>
            </div>
        </div>

        <div class="card">
            <h2>財政與技術</h2>
            <div class="stat-group">國庫資金 <span id="v-money" class="val">$0 B</span></div>
            <div class="stat-group">物價指數 <span id="v-inflation" class="val">1.0x</span></div>
            <div class="stat-group">科研等級 <span id="v-tech" class="val">Lv.1</span></div>
            <div class="progress-bg"><div id="v-tech-bar" class="progress-fill"></div></div>
            <div class="btn-grid">
                <button onclick="actions.printMoney()">緊急印鈔</button>
                <button id="auto-btn" onclick="actions.toggleAuto()" style="grid-column: span 2;">開啟 AI 自動管理模式</button>
            </div>
        </div>

        <div class="card">
            <h2>軍事儲備</h2>
            <div class="stat-group">鋼鐵庫存 <span id="v-steel" class="val">0 T</span></div>
            <div class="stat-group">坦克總量 <span id="v-tanks" class="val">0</span></div>
            <div class="stat-group">月度維護費 <span id="v-upkeep" class="val">$0 B</span></div>
            <div class="log" id="log">系統啟動中...</div>
        </div>
    </div>

    <script>
        // 1. 資料庫配置
        const db = new Dexie("MilitarySimFull");
        db.version(1).stores({ state: 'id' });

        // 2. 初始國家狀態
        let s = {
            id: 'current_nation',
            money: 2000,
            steel: 10000,
            factories: 30, // 預設 30 座
            plants: 5,     // 起始電廠
            tech: 1,
            techExp: 0,
            tanks: 0,
            inflation: 1.0,
            isAuto: false
        };

        // 3. 核心邏輯引擎
        const core = {
            calculate: () => {
                const supply = s.plants * 100;
                const demand = s.factories * 20;
                const pMargin = supply - demand;
                
                // 規模負擔與電力影響
                let eff = (s.tech * 12) / s.factories;
                if (pMargin < 0) eff *= 0.4; // 嚴重缺電 De-buff
                eff = Math.min(1.0, Math.max(0.1, eff));

                // 通膨邏輯 (基礎幣值平衡)
                s.inflation = Math.max(1.0, s.money / 2000);
                
                return { pMargin, eff };
            },
            
            tick: async () => {
                const { pMargin, eff } = core.calculate();
                
                // 每回合固定產出
                const power = s.factories * 50 * eff;
                
                // 科研自動累積
                s.techExp += power * 0.2;
                const nextLv = s.tech * 1000;
                if (s.techExp >= nextLv) {
                    s.tech++;
                    s.techExp = 0;
                    ui.log(`[科研] 突破至等級 ${s.tech}！工業管理能力提升。`);
                }

                // 生產坦克
                const tankCost = Math.max(2, 10 - s.tech);
                const canProduce = Math.floor((power * 0.5) / 50);
                if (s.steel >= canProduce * tankCost) {
                    s.tanks += canProduce;
                    s.steel -= canProduce * tankCost;
                }

                // 財政消耗 (規模越大維護越高)
                const upkeep = (s.factories * 5 + s.plants * 2) * s.inflation;
                s.money -= upkeep;

                if (s.money < 0) ui.log("[警告] 財政破產！產能大幅停擺。");
                
                ui.render(pMargin, eff, upkeep);
                await db.state.put(s);
            }
        };

        // 4. UI 動作介面
        const actions = {
            build: (type) => {
                let cost = (type === 'plant' ? 150 : 300) * s.inflation;
                if (s.money >= cost) {
                    s.money -= cost;
                    type === 'plant' ? s.plants++ : s.factories++;
                    ui.log(`建造${type}成功，花費 $${Math.floor(cost)}B`);
                } else ui.log("資金不足，無法擴建！");
                ui.render(...Object.values(core.calculate()));
            },
            scrap: (type) => {
                if (type === 'plant' && s.plants > 1) s.plants--;
                if (type === 'factory' && s.factories > 1) s.factories--;
                s.money += 50; 
                ui.log(`拆除${type}，減少規模負擔並回收部分資金。`);
                ui.render(...Object.values(core.calculate()));
            },
            printMoney: () => {
                s.money += 1000;
                s.inflation += 0.5;
                ui.log("中央銀行緊急印鈔：資金增加，但引發劇烈通膨！");
            },
            toggleAuto: () => {
                s.isAuto = !s.isAuto;
                document.getElementById('auto-btn').innerText = s.isAuto ? "AI 模式: 運作中" : "AI 模式: 已關閉";
                ui.log(s.isAuto ? "AI 管理員已接管國家。" : "回歸手動操作模式。");
            },
            aiLogic: () => {
                if (!s.isAuto) return;
                const { pMargin, eff } = core.calculate();
                // AI 自動平衡：缺電蓋電廠，效率太低拆工廠
                if (pMargin < 0) actions.build('plant');
                if (eff < 0.5 && s.factories > s.tech * 10) actions.scrap('factory');
                if (s.money < 500) actions.printMoney();
            }
        };

        const ui = {
            render: (pMargin, eff, upkeep) => {
                document.getElementById('v-power').innerText = `${pMargin} MW`;
                document.getElementById('v-power').className = pMargin < 0 ? 'val warn-text' : 'val';
                document.getElementById('v-factories').innerText = s.factories;
                document.getElementById('v-plants').innerText = s.plants;
                document.getElementById('v-eff').innerText = `${Math.floor(eff * 100)}%`;
                document.getElementById('v-money').innerText = `$${Math.floor(s.money)} B`;
                document.getElementById('v-inflation').innerText = `${s.inflation.toFixed(2)}x`;
                document.getElementById('v-tech').innerText = `Lv.${s.tech}`;
                document.getElementById('v-steel').innerText = Math.floor(s.steel);
                document.getElementById('v-tanks').innerText = s.tanks;
                document.getElementById('v-upkeep').innerText = `$${Math.floor(upkeep)} B`;
                document.getElementById('v-tech-bar').style.width = `${(s.techExp / (s.tech * 1000)) * 100}%`;
            },
            log: (msg) => {
                const l = document.getElementById('log');
                l.innerHTML = `<div>> ${msg}</div>` + l.innerHTML;
            }
        };

        // 5. 初始化與循環
        async function init() {
            const saved = await db.state.get('current_nation');
            if (saved) s = saved;
            ui.log("國家存檔已從 IndexedDB 載入。");
            setInterval(core.tick, 3000); // 每 3 秒一個週期
            setInterval(actions.aiLogic, 5000); // AI 每 5 秒決策一次
        }
        init();
    </script>
</body>
</html>
