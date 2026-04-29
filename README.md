<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Black Forge | Buffed Luck Edition</title>
    <script src="https://unpkg.com/react@18/umd/react.development.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;700&family=Spectral:italic,wght@300;500&display=swap" rel="stylesheet">
    <style>
        body { background-color: #0c0a09; color: #d6d3d1; font-family: 'Spectral', serif; overflow: hidden; height: 100vh; }
        .font-gothic { font-family: 'Cinzel', serif; }
        .witch-float { animation: witchFloat 4s ease-in-out infinite; }
        @keyframes witchFloat { 0%, 100% { transform: translateY(0) rotate(-1deg); } 50% { transform: translateY(-10px) rotate(1deg); } }
        .reveal-card { animation: reveal 0.5s cubic-bezier(0.175, 0.885, 0.32, 1.275); }
        @keyframes reveal { 0% { transform: scale(0.5); opacity: 0; } 100% { transform: scale(1); opacity: 1; } }
        .screen-shake { animation: shake 0.2s ease-in-out; }
        @keyframes shake { 0%, 100% { transform: translateX(0); } 25% { transform: translateX(-5px); } 75% { transform: translateX(5px); } }
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }
        .custom-scrollbar::-webkit-scrollbar-track { background: #1c1917; }
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #444; }
        .divine-glow { filter: drop-shadow(0 0 15px #fbbf24); animation: pulse-glow 1.5s infinite; }
        @keyframes pulse-glow { 0%, 100% { opacity: 1; filter: drop-shadow(0 0 20px #fbbf24); } 50% { opacity: 0.8; filter: drop-shadow(0 0 5px #fbbf24); } }
    </style>
</head>
<body>
    <div id="root"></div>

    <script type="text/babel">
        const { useState, useEffect, useRef } = React;

        const useAudio = () => {
            const audioCtx = useRef(null);
            const initAudio = () => {
                if (!audioCtx.current) audioCtx.current = new (window.AudioContext || window.webkitAudioContext)();
                if (audioCtx.current.state === 'suspended') audioCtx.current.resume();
            };
            const playSound = (type) => {
                initAudio();
                const ctx = audioCtx.current;
                const osc = ctx.createOscillator();
                const gain = ctx.createGain();
                osc.connect(gain); gain.connect(ctx.destination);
                if (type === 'forge') {
                    osc.type = 'triangle'; osc.frequency.setValueAtTime(150, ctx.currentTime);
                    gain.gain.setValueAtTime(0.3, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.3);
                } else if (type === 'divine') {
                    osc.type = 'sine'; osc.frequency.setValueAtTime(880, ctx.currentTime);
                    gain.gain.setValueAtTime(0.1, ctx.currentTime);
                    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 1);
                } else {
                    osc.frequency.setValueAtTime(400, ctx.currentTime);
                    gain.gain.setValueAtTime(0.05, ctx.currentTime);
                }
                osc.start(); osc.stop(ctx.currentTime + (type === 'divine' ? 1 : 0.3));
            };
            return { playSound };
        };

        const RARITIES = {
            COMMON: { name: 'Common', weight: 6000, color: '#a8a29e', value: 5 },
            UNCOMMON: { name: 'Uncommon', weight: 2500, color: '#4ade80', value: 15 },
            RARE: { name: 'Rare', weight: 1000, color: '#3b82f6', value: 40 },
            EPIC: { name: 'Epic', weight: 400, color: '#a855f7', value: 100 },
            LEGENDARY: { name: 'Legendary', weight: 85, color: '#f97316', value: 300 },
            MYTHIC: { name: 'Mythic', weight: 14, color: '#ef4444', value: 800 },
            DIVINE: { name: 'Divine', weight: 1, color: '#fbbf24', value: 2500 }
        };

        const WEAPON_TEMPLATES = [
            { type: "Zweihänder", icon: "🗡️", desc: "Its reach is as long as the list of its victims." },
            { type: "Cursed Dagger", icon: "🔪", desc: "It hungers for the blood of its wielder." },
            { type: "Greatbow", icon: "🏹", desc: "Fires bolts that sound like lightning." },
            { type: "Soul Staff", icon: "🪄", desc: "A conduit for forbidden energies." },
            { type: "War Pick", icon: "⛏️", desc: "Finds the cracks in kingly armor." },
            { type: "Executioner's Axe", icon: "🪓", desc: "A heavy burden for the judge." }
        ];

        const App = () => {
            const { playSound } = useAudio();
            const [inventory, setInventory] = useState([]);
            const [essence, setEssence] = useState(0);
            const [luck, setLuck] = useState(0);
            const [luckMultiplier, setLuckMultiplier] = useState(25);
            const [lastItem, setLastItem] = useState(null);
            const [view, setView] = useState('forge');
            const [isRolling, setIsRolling] = useState(false);
            const [shaking, setShaking] = useState(false);
            const [confirmSale, setConfirmSale] = useState(null);

            const roll = () => {
                if (isRolling) return;
                setIsRolling(true); setLastItem(null); playSound('forge');
                
                setTimeout(() => {
                    let totalWeight = 0;
                    const weightedList = Object.keys(RARITIES).map(key => {
                        let weight = RARITIES[key].weight;
                        
                        // NEW LUCK LOGIC: 
                        // 1. Boost high tiers
                        if (luck > 0 && (key === 'MYTHIC' || key === 'DIVINE' || key === 'LEGENDARY')) {
                            weight *= luckMultiplier; 
                        }
                        // 2. Trash removal: Reduce Common/Uncommon weight while luck is active
                        if (luck > 0 && (key === 'COMMON' || key === 'UNCOMMON')) {
                            weight /= 4; 
                        }

                        totalWeight += weight;
                        return { key, weight };
                    });

                    let random = Math.random() * totalWeight;
                    let selectedKey = 'COMMON';

                    for (const item of weightedList) {
                        if (random < item.weight) {
                            selectedKey = item.key;
                            break;
                        }
                        random -= item.weight;
                    }

                    const wT = WEAPON_TEMPLATES[Math.floor(Math.random() * WEAPON_TEMPLATES.length)];
                    const newItem = { 
                        id: Date.now(), 
                        name: `${RARITIES[selectedKey].name} ${wT.type}`, 
                        icon: wT.icon, 
                        rarity: RARITIES[selectedKey].name, 
                        desc: wT.desc, 
                        val: RARITIES[selectedKey].value, 
                        color: RARITIES[selectedKey].color 
                    };

                    if (selectedKey === 'DIVINE' || selectedKey === 'MYTHIC') { 
                        playSound('divine'); setShaking(true); setTimeout(() => setShaking(false), 300); 
                    }
                    
                    setLastItem(newItem); 
                    setInventory(p => [newItem, ...p]);
                    if (luck > 0) setLuck(l => l - 1);
                    setIsRolling(false);
                }, 600);
            };

            const sellItem = () => {
                if (!confirmSale) return;
                playSound('click');
                setEssence(e => e + confirmSale.val);
                setInventory(inv => inv.filter(i => i.id !== confirmSale.id));
                setConfirmSale(null);
            };

            return (
                <div className={`h-screen w-full flex flex-col transition-colors duration-500 ${shaking ? 'screen-shake bg-red-900/10' : ''}`}>
                    <nav className="p-4 border-b border-stone-800 flex justify-between bg-stone-900/60 z-30">
                        <div>
                            <h1 className="font-gothic text-xl text-stone-200 tracking-tighter">THE BLACK FORGE</h1>
                            <div className="text-[10px] text-purple-500 font-bold uppercase tracking-widest">
                                Essence: {essence} | Luck: {luck} | Items: {inventory.length}
                            </div>
                        </div>
                        <div className="flex gap-2">
                            {['forge', 'shop', 'inventory'].map(v => (
                                <button key={v} onClick={() => { playSound('click'); setView(v); }} className={`px-4 py-1 text-xs font-gothic rounded uppercase transition ${view === v ? 'bg-stone-100 text-stone-900' : 'text-stone-500 hover:text-stone-300'}`}>{v}</button>
                            ))}
                        </div>
                    </nav>

                    <main className="flex-1 relative overflow-hidden">
                        {view === 'forge' && (
                            <div className="h-full flex flex-col items-center justify-center space-y-8 animate-in fade-in">
                                {luck > 0 ? (
                                    <div className="text-purple-400 font-bold text-xs uppercase tracking-[0.3em] animate-pulse text-center">
                                        ✨ LUCK ACTIVE: HIGH TIERS BUFFED / COMMONS NERFED ✨
                                    </div>
                                ) : <div className="h-4"></div>}
                                
                                <div className="w-64 h-96 border border-stone-800 rounded-xl bg-stone-900/40 flex flex-col items-center justify-center relative shadow-2xl p-6">
                                    {lastItem ? (
                                        <div className="reveal-card text-center">
                                            <div className={`text-7xl mb-6 drop-shadow-2xl ${lastItem.rarity === 'Divine' ? 'divine-glow' : ''}`}>{lastItem.icon}</div>
                                            <div className="text-[10px] font-bold uppercase mb-2" style={{color: lastItem.color}}>{lastItem.rarity}</div>
                                            <div className="text-2xl font-gothic mb-4 text-white">{lastItem.name}</div>
                                            <div className="text-xs text-stone-500 italic">"{lastItem.desc}"</div>
                                        </div>
                                    ) : <div className="text-stone-800 font-gothic opacity-30">STRIKE THE ANVIL</div>}
                                </div>
                                <button onClick={roll} disabled={isRolling} className="px-20 py-5 bg-stone-900 border-2 border-stone-800 font-gothic text-2xl hover:border-red-900 hover:text-red-500 transition-all uppercase active:scale-95">Forge Steel</button>
                            </div>
                        )}

                        {view === 'shop' && (
                            <div className="h-full flex flex-col items-center p-8 gap-8 animate-in slide-in-from-right overflow-y-auto custom-scrollbar">
                                <div className="relative text-center">
                                    <div className="witch-float text-9xl">🧙‍♀️</div>
                                    <div className="mt-6 bg-stone-100 p-4 rounded-xl text-stone-900 text-xs font-bold w-64 italic shadow-xl">"I've tweaked the brew... you'll find far fewer common scraps now."</div>
                                </div>
                                
                                <div className="w-full max-w-sm space-y-4 pb-12">
                                    <ShopButton name="Luck Vial (+10)" cost={100} desc="10 boosted rolls" onBuy={() => { if(essence >= 100){ setEssence(e=>e-100); setLuck(l=>l+10); playSound('divine'); }}} />
                                    <ShopButton name="Witch's Gaze (+50)" cost={400} desc="50 boosted rolls" onBuy={() => { if(essence >= 400){ setEssence(e=>e-400); setLuck(l=>l+50); playSound('divine'); }}} />
                                    <ShopButton name="Soul Harvest (+150)" cost={1000} desc="150 boosted rolls" onBuy={() => { if(essence >= 1000){ setEssence(e=>e-1000); setLuck(l=>l+150); playSound('divine'); }}} />
                                    
                                    <h3 className="font-gothic text-stone-500 text-center uppercase tracking-widest text-xs border-b border-stone-800 pb-2 pt-4">Rituals (Permanent)</h3>
                                    <ShopButton name="Sharpened Rites" cost={2000} desc={`Luck Multiplier (+5) | Current: ${luckMultiplier}x`} onBuy={() => { if(essence >= 2000){ setEssence(e=>e-2000); setLuckMultiplier(m=>m+5); playSound('divine'); }}} />
                                </div>
                            </div>
                        )}

                        {view === 'inventory' && (
                            <div className="p-8 h-full overflow-y-auto custom-scrollbar animate-in slide-in-from-left">
                                <div className="grid grid-cols-2 sm:grid-cols-4 md:grid-cols-6 lg:grid-cols-8 gap-4">
                                    {inventory.map(item => (
                                        <div key={item.id} onClick={() => setConfirmSale(item)} className="aspect-square bg-stone-900 border border-stone-800 rounded-lg flex flex-col items-center justify-center relative cursor-pointer hover:border-red-500 transition-all group overflow-hidden">
                                            <div className="absolute top-0 left-0 w-full h-1" style={{backgroundColor: item.color}}></div>
                                            <div className={`text-3xl mb-1 ${item.rarity === 'Divine' ? 'divine-glow' : ''}`}>{item.icon}</div>
                                            <div className="text-[8px] uppercase font-bold text-stone-500 px-2 text-center truncate w-full">{item.name}</div>
                                            <div className="absolute inset-0 bg-red-900/40 opacity-0 group-hover:opacity-100 flex items-center justify-center text-[10px] font-bold text-white uppercase">Sell ({item.val})</div>
                                        </div>
                                    ))}
                                </div>
                            </div>
                        )}
                    </main>

                    {confirmSale && (
                        <div className="fixed inset-0 z-50 flex items-center justify-center bg-black/90 backdrop-blur-sm p-4 text-center">
                            <div className="bg-stone-900 border border-stone-800 p-8 rounded-2xl max-w-xs w-full shadow-2xl animate-in zoom-in">
                                <div className="text-5xl mb-4">{confirmSale.icon}</div>
                                <h3 className="font-gothic text-xl mb-6 text-white uppercase">Sell {confirmSale.name}?</h3>
                                <div className="flex gap-4">
                                    <button onClick={sellItem} className="flex-1 py-3 bg-red-900 text-white font-bold text-xs uppercase rounded">Confirm ({confirmSale.val})</button>
                                    <button onClick={() => setConfirmSale(null)} className="flex-1 py-3 bg-stone-800 text-stone-400 font-bold text-xs uppercase rounded">Cancel</button>
                                </div>
                            </div>
                        </div>
                    )}
                </div>
            );
        };

        const ShopButton = ({ name, cost, desc, onBuy }) => (
            <button onClick={onBuy} className="w-full bg-stone-900/80 p-4 border border-stone-800 rounded-xl flex flex-col hover:bg-stone-800 hover:border-purple-900 transition text-left group">
                <div className="flex justify-between items-center w-full mb-1">
                    <span className="font-gothic text-sm group-hover:text-purple-400">{name}</span>
                    <span className="bg-stone-950 px-3 py-1 rounded text-purple-500 font-bold text-[10px]">{cost} Ess</span>
                </div>
                <span className="text-[9px] text-stone-500 uppercase tracking-tighter">{desc}</span>
            </button>
        );

        const root = ReactDOM.createRoot(document.getElementById('root'));
        root.render(<App />);
    </script>
</body>
</html>
