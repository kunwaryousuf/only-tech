import { useState, useEffect, useRef } from "react";
import * as THREE from "three";

const CATEGORIES = [
  { id: "smartphones", label: "Smartphones", icon: "📱" },
  { id: "laptops", label: "Laptops", icon: "💻" },
  { id: "audio", label: "Audio", icon: "🎧" },
  { id: "gaming", label: "Gaming", icon: "🎮" },
  { id: "cameras", label: "Cameras", icon: "📷" },
  { id: "wearables", label: "Wearables", icon: "⌚" },
  { id: "accessories", label: "Accessories", icon: "🔌" },
  { id: "tvs", label: "TVs & Displays", icon: "🖥️" },
];

const SAMPLE_PRODUCTS = [
  { id: 1, name: "Pro Max Ultra 15", price: 1299, category: "smartphones", seller: "TechStore", rating: 4.8, reviews: 320, desc: "Latest flagship with 200MP camera and 5nm chip.", stock: 12 },
  { id: 2, name: "UltraBook Air X1", price: 999, category: "laptops", seller: "LaptopWorld", rating: 4.6, reviews: 180, desc: "Thin & light powerhouse with 24h battery.", stock: 7 },
  { id: 3, name: "SoundWave Pro Headphones", price: 349, category: "audio", seller: "AudioElite", rating: 4.9, reviews: 540, desc: "Active noise cancellation, 40h playtime.", stock: 20 },
  { id: 4, name: "GamePad Elite Z", price: 89, category: "gaming", seller: "GameZone", rating: 4.7, reviews: 210, desc: "Ergonomic wireless controller for PC & console.", stock: 35 },
  { id: 5, name: "Alpha Mirrorless 7", price: 2199, category: "cameras", seller: "CameraHub", rating: 4.8, reviews: 95, desc: "Full-frame 42MP sensor with 8K video.", stock: 4 },
  { id: 6, name: "SmartWatch Series 9", price: 429, category: "wearables", seller: "TechStore", rating: 4.5, reviews: 670, desc: "Health tracking, ECG, GPS, always-on display.", stock: 18 },
  { id: 7, name: "Turbo Charger 140W", price: 59, category: "accessories", seller: "PowerUp", rating: 4.4, reviews: 430, desc: "GaN technology, charges laptop in 45 min.", stock: 50 },
  { id: 8, name: 'OLED Monitor 27"', price: 799, category: "tvs", seller: "DisplayPro", rating: 4.9, reviews: 120, desc: "4K 144Hz OLED, perfect blacks, HDR1000.", stock: 8 },
  { id: 9, name: "Pixel Buds Ultra", price: 199, category: "audio", seller: "AudioElite", rating: 4.6, reviews: 280, desc: "True wireless, adaptive EQ, 8h battery.", stock: 25 },
  { id: 10, name: "Gaming Laptop RX", price: 1799, category: "laptops", seller: "GameZone", rating: 4.7, reviews: 88, desc: "RTX 4080, i9, 240Hz display.", stock: 5 },
  { id: 11, name: "Foldable Phone Z5", price: 1899, category: "smartphones", seller: "TechStore", rating: 4.3, reviews: 145, desc: "Compact fold design, IPX8 rated.", stock: 9 },
  { id: 12, name: "VR Headset Pro", price: 549, category: "gaming", seller: "GameZone", rating: 4.5, reviews: 310, desc: "Standalone VR, 4K per eye, 3h battery.", stock: 14 },
];

const CATEGORY_COLORS = {
  smartphones: "#3b82f6", laptops: "#8b5cf6", audio: "#06b6d4",
  gaming: "#f59e0b", cameras: "#10b981", wearables: "#ec4899",
  accessories: "#6366f1", tvs: "#ef4444",
};

function Hero3D() {
  const mountRef = useRef(null);
  useEffect(() => {
    const el = mountRef.current;
    if (!el) return;
    const W = el.clientWidth || 800, H = el.clientHeight || 480;
    const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
    renderer.setSize(W, H);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
    el.appendChild(renderer.domElement);
    const scene = new THREE.Scene();
    const camera = new THREE.PerspectiveCamera(60, W / H, 0.1, 100);
    camera.position.set(0, 0, 5);
    scene.add(new THREE.AmbientLight(0xffffff, 0.4));
    const dl1 = new THREE.DirectionalLight(0x60a5fa, 2.5);
    dl1.position.set(4, 5, 5);
    scene.add(dl1);
    const dl2 = new THREE.DirectionalLight(0xa78bfa, 1.8);
    dl2.position.set(-4, -2, 3);
    scene.add(dl2);
    const dl3 = new THREE.DirectionalLight(0x34d399, 1);
    dl3.position.set(0, -4, -2);
    scene.add(dl3);

    const geos = [
      new THREE.BoxGeometry(0.48, 0.48, 0.48),
      new THREE.OctahedronGeometry(0.34),
      new THREE.TetrahedronGeometry(0.4),
      new THREE.IcosahedronGeometry(0.3),
      new THREE.TorusGeometry(0.27, 0.09, 16, 32),
      new THREE.CylinderGeometry(0, 0.32, 0.56, 6),
      new THREE.DodecahedronGeometry(0.3),
    ];
    const palette = [0x3b82f6, 0x8b5cf6, 0x06b6d4, 0xf59e0b, 0x10b981, 0xec4899, 0x6366f1, 0xef4444, 0x60a5fa, 0xa78bfa, 0x34d399];
    const shapes = [];
    for (let i = 0; i < 32; i++) {
      const mat = new THREE.MeshPhongMaterial({
        color: palette[i % palette.length], shininess: 100,
        transparent: true, opacity: i % 6 === 0 ? 0.25 : 0.78,
        wireframe: i % 7 === 0,
      });
      const mesh = new THREE.Mesh(geos[i % geos.length], mat);
      const r = 2.0 + Math.random() * 2.8;
      const theta = Math.random() * Math.PI * 2;
      const phi = (Math.random() - 0.5) * Math.PI * 0.9;
      mesh.position.set(r * Math.cos(theta) * Math.cos(phi), r * Math.sin(phi), r * Math.sin(theta) * Math.cos(phi) - 0.5);
      mesh.rotation.set(Math.random() * 6, Math.random() * 6, Math.random() * 6);
      mesh.userData = {
        rx: (Math.random() - 0.5) * 0.013, ry: (Math.random() - 0.5) * 0.019, rz: (Math.random() - 0.5) * 0.011,
        fs: 0.5 + Math.random() * 0.9, fa: 0.07 + Math.random() * 0.13, fo: Math.random() * Math.PI * 2, by: r * Math.sin(phi),
      };
      scene.add(mesh); shapes.push(mesh);
    }

    const ring1 = new THREE.Mesh(new THREE.TorusGeometry(1.15, 0.022, 16, 128), new THREE.MeshBasicMaterial({ color: 0x3b82f6, transparent: true, opacity: 0.55 }));
    ring1.rotation.x = Math.PI / 2.4; scene.add(ring1);
    const ring2 = new THREE.Mesh(new THREE.TorusGeometry(1.7, 0.014, 16, 128), new THREE.MeshBasicMaterial({ color: 0xa78bfa, transparent: true, opacity: 0.38 }));
    ring2.rotation.x = Math.PI / 3.2; ring2.rotation.z = Math.PI / 5; scene.add(ring2);
    const ring3 = new THREE.Mesh(new THREE.TorusGeometry(2.3, 0.009, 16, 128), new THREE.MeshBasicMaterial({ color: 0x34d399, transparent: true, opacity: 0.22 }));
    ring3.rotation.x = Math.PI / 4; ring3.rotation.y = Math.PI / 8; scene.add(ring3);

    const pCount = 400;
    const pPos = new Float32Array(pCount * 3);
    for (let i = 0; i < pCount * 3; i++) pPos[i] = (Math.random() - 0.5) * 16;
    const pGeo = new THREE.BufferGeometry();
    pGeo.setAttribute("position", new THREE.BufferAttribute(pPos, 3));
    scene.add(new THREE.Points(pGeo, new THREE.PointsMaterial({ color: 0x60a5fa, size: 0.022, transparent: true, opacity: 0.55 })));

    let mx = 0, my = 0;
    const onM = e => { mx = (e.clientX / window.innerWidth - 0.5) * 2; my = -(e.clientY / window.innerHeight - 0.5) * 2; };
    window.addEventListener("mousemove", onM);

    let t = 0, rafId;
    const animate = () => {
      rafId = requestAnimationFrame(animate);
      t += 0.016;
      shapes.forEach(m => {
        m.rotation.x += m.userData.rx; m.rotation.y += m.userData.ry; m.rotation.z += m.userData.rz;
        m.position.y = m.userData.by + Math.sin(t * m.userData.fs + m.userData.fo) * m.userData.fa;
      });
      ring1.rotation.z += 0.005; ring2.rotation.y += 0.004; ring3.rotation.z -= 0.002;
      camera.position.x += (mx * 0.45 - camera.position.x) * 0.04;
      camera.position.y += (my * 0.3 - camera.position.y) * 0.04;
      camera.lookAt(0, 0, 0);
      renderer.render(scene, camera);
    };
    animate();

    const onResize = () => {
      const W2 = el.clientWidth, H2 = el.clientHeight;
      if (!W2 || !H2) return;
      renderer.setSize(W2, H2); camera.aspect = W2 / H2; camera.updateProjectionMatrix();
    };
    window.addEventListener("resize", onResize);
    return () => {
      cancelAnimationFrame(rafId);
      window.removeEventListener("mousemove", onM);
      window.removeEventListener("resize", onResize);
      renderer.dispose();
      if (el.contains(renderer.domElement)) el.removeChild(renderer.domElement);
    };
  }, []);
  return <div ref={mountRef} style={{ position: "absolute", inset: 0, zIndex: 0 }} />;
}

function StarRating({ rating }) {
  return (
    <span style={{ color: "#f59e0b", fontSize: 13 }}>
      {"★".repeat(Math.floor(rating))}{"☆".repeat(5 - Math.floor(rating))}
      <span style={{ color: "#6b7280", marginLeft: 4 }}>{rating}</span>
    </span>
  );
}

function Modal({ children, onClose }) {
  return (
    <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.55)", zIndex: 1000, display: "flex", alignItems: "center", justifyContent: "center", padding: 20 }} onClick={onClose}>
      <div onClick={e => e.stopPropagation()} style={{ background: "#fff", borderRadius: 24, maxWidth: 480, width: "100%", maxHeight: "92vh", overflowY: "auto", boxShadow: "0 32px 80px rgba(0,0,0,0.3)" }}>
        {children}
      </div>
    </div>
  );
}

function GoogleBtn({ onClick, label }) {
  const [hov, setHov] = useState(false);
  return (
    <button onClick={onClick}
      onMouseEnter={() => setHov(true)} onMouseLeave={() => setHov(false)}
      style={{ width: "100%", display: "flex", alignItems: "center", justifyContent: "center", gap: 10, padding: "11px 0", border: "1.5px solid #e5e7eb", borderRadius: 12, background: hov ? "#f8fafc" : "#fff", fontWeight: 600, fontSize: 14, cursor: "pointer", color: "#374151", boxShadow: hov ? "0 2px 10px rgba(0,0,0,0.1)" : "0 1px 3px rgba(0,0,0,0.06)", transition: "all 0.15s" }}>
      <svg width="20" height="20" viewBox="0 0 48 48">
        <path fill="#FFC107" d="M43.6 20H24v8h11.3C33.7 33.1 29.3 36 24 36c-6.6 0-12-5.4-12-12s5.4-12 12-12c3.1 0 5.8 1.1 7.9 3l5.7-5.7C34.1 6.5 29.3 4 24 4 12.9 4 4 12.9 4 24s8.9 20 20 20c11 0 19.7-8 19.7-20 0-1.3-.1-2.7-.1-4z"/>
        <path fill="#FF3D00" d="M6.3 14.7l6.6 4.8C14.6 15.1 18.9 12 24 12c3.1 0 5.8 1.1 7.9 3l5.7-5.7C34.1 6.5 29.3 4 24 4 16.3 4 9.7 8.4 6.3 14.7z"/>
        <path fill="#4CAF50" d="M24 44c5.2 0 9.9-1.9 13.5-5.1l-6.3-5.1C29.4 35.6 26.8 36 24 36c-5.2 0-9.6-2.9-11.3-7.1l-6.6 4.8C9.8 39.7 16.4 44 24 44z"/>
        <path fill="#1976D2" d="M43.6 20H24v8h11.3c-.8 2.2-2.3 4.1-4.2 5.5l6.3 5.1C41.3 35.2 44 30 44 24c0-1.3-.1-2.7-.4-4z"/>
      </svg>
      {label}
    </button>
  );
}

function AuthModal({ mode, onClose, onAuth }) {
  const [tab, setTab] = useState(mode || "signin");
  const [role, setRole] = useState("buyer");
  const [form, setForm] = useState({ name: "", email: "", password: "", storeName: "" });
  const [error, setError] = useState("");
  const inp = { width: "100%", padding: "10px 13px", border: "1.5px solid #e5e7eb", borderRadius: 11, fontSize: 14, boxSizing: "border-box", outline: "none", fontFamily: "inherit", marginBottom: 11 };

  const handleSubmit = () => {
    if (!form.email || !form.password) { setError("Please fill all required fields."); return; }
    if (tab === "signup" && !form.name) { setError("Please enter your name."); return; }
    if (tab === "signup" && role === "seller" && !form.storeName) { setError("Please enter store name."); return; }
    onAuth({ ...form, role, tab, provider: "email" });
  };

  const handleGoogle = () => {
    onAuth({ name: "Google User", email: "googleuser@gmail.com", role, storeName: role === "seller" ? "Google Store" : "", tab: "signin", provider: "google" });
  };

  return (
    <Modal onClose={onClose}>
      <div style={{ padding: "28px 30px 32px" }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10, marginBottom: 20 }}>
          <div style={{ background: "#111", color: "#fff", borderRadius: 10, padding: "5px 10px", fontWeight: 900, fontSize: 16 }}>OT</div>
          <span style={{ fontWeight: 800, fontSize: 18 }}>OnlyTech</span>
        </div>
        <div style={{ display: "flex", background: "#f3f4f6", borderRadius: 11, padding: 4, marginBottom: 20 }}>
          {["signin", "signup"].map(t => (
            <button key={t} onClick={() => setTab(t)} style={{ flex: 1, padding: "8px 0", border: "none", borderRadius: 8, fontWeight: 600, fontSize: 14, cursor: "pointer", background: tab === t ? "#fff" : "transparent", color: tab === t ? "#111" : "#6b7280", boxShadow: tab === t ? "0 1px 5px rgba(0,0,0,0.1)" : "none", transition: "all 0.15s" }}>
              {t === "signin" ? "Sign In" : "Sign Up"}
            </button>
          ))}
        </div>
        <div style={{ marginBottom: 16 }}>
          <div style={{ fontSize: 11, fontWeight: 700, color: "#9ca3af", textTransform: "uppercase", letterSpacing: "0.07em", marginBottom: 8 }}>I want to</div>
          <div style={{ display: "flex", gap: 10 }}>
            {[{ r: "buyer", icon: "🛒", label: "Buy Products" }, { r: "seller", icon: "🏪", label: "Sell Products" }].map(({ r, icon, label }) => (
              <button key={r} onClick={() => setRole(r)} style={{ flex: 1, padding: "10px 0", border: `2px solid ${role === r ? "#111" : "#e5e7eb"}`, borderRadius: 11, fontWeight: 600, fontSize: 13, cursor: "pointer", background: role === r ? "#111" : "#fff", color: role === r ? "#fff" : "#374151", transition: "all 0.15s" }}>
                {icon} {label}
              </button>
            ))}
          </div>
        </div>
        <GoogleBtn onClick={handleGoogle} label={`Continue with Google as ${role === "buyer" ? "Buyer" : "Seller"}`} />
        <div style={{ display: "flex", alignItems: "center", gap: 10, margin: "14px 0" }}>
          <div style={{ flex: 1, height: 1, background: "#e5e7eb" }} />
          <span style={{ fontSize: 12, color: "#9ca3af" }}>or with email</span>
          <div style={{ flex: 1, height: 1, background: "#e5e7eb" }} />
        </div>
        {tab === "signup" && <input placeholder="Full Name *" value={form.name} onChange={e => setForm(f => ({ ...f, name: e.target.value }))} style={inp} />}
        <input placeholder="Email address *" type="email" value={form.email} onChange={e => setForm(f => ({ ...f, email: e.target.value }))} style={inp} />
        <input placeholder="Password *" type="password" value={form.password} onChange={e => setForm(f => ({ ...f, password: e.target.value }))} style={inp} />
        {tab === "signup" && role === "seller" && <input placeholder="Store Name *" value={form.storeName} onChange={e => setForm(f => ({ ...f, storeName: e.target.value }))} style={inp} />}
        {error && <div style={{ color: "#ef4444", fontSize: 13, marginBottom: 10 }}>{error}</div>}
        <button onClick={handleSubmit} style={{ width: "100%", padding: "12px 0", background: "#111", color: "#fff", border: "none", borderRadius: 11, fontWeight: 700, fontSize: 15, cursor: "pointer" }}>
          {tab === "signin" ? "Sign In" : "Create Account"}
        </button>
        <div style={{ textAlign: "center", marginTop: 14, fontSize: 13, color: "#6b7280" }}>
          {tab === "signin" ? "New here? " : "Already have an account? "}
          <span onClick={() => setTab(tab === "signin" ? "signup" : "signin")} style={{ color: "#111", fontWeight: 700, cursor: "pointer", textDecoration: "underline" }}>
            {tab === "signin" ? "Sign Up" : "Sign In"}
          </span>
        </div>
      </div>
    </Modal>
  );
}

function ProductCard({ product, onAddToCart, onView }) {
  const color = CATEGORY_COLORS[product.category];
  const cat = CATEGORIES.find(c => c.id === product.category);
  const [hov, setHov] = useState(false);
  return (
    <div onClick={() => onView(product)}
      onMouseEnter={() => setHov(true)} onMouseLeave={() => setHov(false)}
      style={{ background: "#fff", border: "1px solid #e5e7eb", borderRadius: 16, overflow: "hidden", cursor: "pointer", transition: "box-shadow 0.2s, transform 0.15s", boxShadow: hov ? "0 12px 40px rgba(0,0,0,0.14)" : "0 1px 4px rgba(0,0,0,0.06)", transform: hov ? "translateY(-4px)" : "none", display: "flex", flexDirection: "column" }}>
      <div style={{ height: 155, background: `linear-gradient(135deg, ${color}15, ${color}38)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 60 }}>{cat?.icon}</div>
      <div style={{ padding: "13px 15px", flex: 1, display: "flex", flexDirection: "column", gap: 5 }}>
        <span style={{ fontSize: 10, fontWeight: 700, color, background: `${color}15`, padding: "2px 8px", borderRadius: 20, alignSelf: "flex-start", textTransform: "uppercase", letterSpacing: "0.06em" }}>{cat?.label}</span>
        <div style={{ fontWeight: 700, fontSize: 15, color: "#111", lineHeight: 1.3 }}>{product.name}</div>
        <div style={{ fontSize: 12, color: "#6b7280", lineHeight: 1.5, flex: 1 }}>{product.desc}</div>
        <StarRating rating={product.rating} />
        <div style={{ fontSize: 11, color: "#9ca3af" }}>by {product.seller} · {product.reviews} reviews</div>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginTop: 8 }}>
          <div style={{ fontWeight: 800, fontSize: 20, color: "#111" }}>${product.price.toLocaleString()}</div>
          <button onClick={e => { e.stopPropagation(); onAddToCart(product); }} style={{ background: "#111", color: "#fff", border: "none", borderRadius: 8, padding: "8px 15px", fontWeight: 600, fontSize: 13, cursor: "pointer" }}
            onMouseEnter={e => e.currentTarget.style.background = "#374151"}
            onMouseLeave={e => e.currentTarget.style.background = "#111"}>Add to Cart</button>
        </div>
      </div>
    </div>
  );
}

function ProductDetailModal({ product, onClose, onAddToCart, isLoggedIn, onLoginPrompt }) {
  const color = CATEGORY_COLORS[product.category];
  const cat = CATEGORIES.find(c => c.id === product.category);
  const [qty, setQty] = useState(1);
  return (
    <Modal onClose={onClose}>
      <div style={{ height: 190, background: `linear-gradient(135deg, ${color}20, ${color}45)`, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 80, borderRadius: "24px 24px 0 0" }}>{cat?.icon}</div>
      <div style={{ padding: "22px 28px 28px" }}>
        <div style={{ display: "flex", alignItems: "flex-start", justifyContent: "space-between", gap: 12 }}>
          <div>
            <div style={{ fontWeight: 800, fontSize: 21, color: "#111", marginBottom: 3 }}>{product.name}</div>
            <div style={{ fontSize: 13, color: "#6b7280" }}>Sold by <b style={{ color: "#111" }}>{product.seller}</b></div>
          </div>
          <div style={{ fontWeight: 800, fontSize: 24, color: "#111", whiteSpace: "nowrap" }}>${product.price.toLocaleString()}</div>
        </div>
        <div style={{ margin: "10px 0" }}><StarRating rating={product.rating} /> <span style={{ fontSize: 12, color: "#9ca3af" }}>({product.reviews})</span></div>
        <div style={{ fontSize: 14, color: "#374151", lineHeight: 1.7, marginBottom: 14 }}>{product.desc}</div>
        <div style={{ fontSize: 13, color: product.stock < 5 ? "#ef4444" : "#10b981", fontWeight: 600, marginBottom: 16 }}>
          {product.stock < 5 ? `⚠️ Only ${product.stock} left!` : `✅ In Stock (${product.stock})`}
        </div>
        <div style={{ display: "flex", gap: 12, marginBottom: 16 }}>
          <div style={{ display: "flex", alignItems: "center", border: "1.5px solid #e5e7eb", borderRadius: 10, overflow: "hidden" }}>
            <button onClick={() => setQty(q => Math.max(1, q - 1))} style={{ padding: "8px 14px", border: "none", background: "#f9fafb", cursor: "pointer", fontSize: 16, fontWeight: 700 }}>−</button>
            <span style={{ padding: "8px 16px", fontWeight: 600 }}>{qty}</span>
            <button onClick={() => setQty(q => Math.min(product.stock, q + 1))} style={{ padding: "8px 14px", border: "none", background: "#f9fafb", cursor: "pointer", fontSize: 16, fontWeight: 700 }}>+</button>
          </div>
          <button onClick={() => { isLoggedIn ? onAddToCart(product, qty) : onLoginPrompt(); onClose(); }} style={{ flex: 1, padding: "12px 0", background: "#111", color: "#fff", border: "none", borderRadius: 10, fontWeight: 700, fontSize: 15, cursor: "pointer" }}>Add to Cart</button>
        </div>
        <button onClick={onClose} style={{ width: "100%", padding: "10px 0", background: "#f3f4f6", color: "#374151", border: "none", borderRadius: 10, fontWeight: 600, fontSize: 14, cursor: "pointer" }}>Close</button>
      </div>
    </Modal>
  );
}

function CartModal({ cart, onClose, onRemove, onCheckout }) {
  const total = cart.reduce((s, i) => s + i.price * (i.qty || 1), 0);
  return (
    <Modal onClose={onClose}>
      <div style={{ padding: 28 }}>
        <div style={{ fontWeight: 800, fontSize: 20, marginBottom: 20 }}>🛒 Your Cart</div>
        {cart.length === 0 ? (
          <div style={{ textAlign: "center", color: "#9ca3af", padding: "40px 0" }}>Your cart is empty.</div>
        ) : (<>
          {cart.map((item, i) => (
            <div key={i} style={{ display: "flex", alignItems: "center", gap: 12, padding: "12px 0", borderBottom: "1px solid #f3f4f6" }}>
              <div style={{ fontSize: 28 }}>{CATEGORIES.find(c => c.id === item.category)?.icon}</div>
              <div style={{ flex: 1 }}>
                <div style={{ fontWeight: 600, fontSize: 14 }}>{item.name}</div>
                <div style={{ fontSize: 12, color: "#6b7280" }}>Qty: {item.qty || 1}</div>
              </div>
              <div style={{ fontWeight: 700 }}>${(item.price * (item.qty || 1)).toLocaleString()}</div>
              <button onClick={() => onRemove(i)} style={{ background: "none", border: "none", cursor: "pointer", color: "#ef4444", fontSize: 20, lineHeight: 1 }}>×</button>
            </div>
          ))}
          <div style={{ display: "flex", justifyContent: "space-between", margin: "16px 0", fontWeight: 800, fontSize: 18 }}>
            <span>Total</span><span>${total.toLocaleString()}</span>
          </div>
          <button onClick={onCheckout} style={{ width: "100%", padding: "13px 0", background: "#111", color: "#fff", border: "none", borderRadius: 11, fontWeight: 700, fontSize: 15, cursor: "pointer" }}>Checkout →</button>
        </>)}
        <button onClick={onClose} style={{ width: "100%", padding: "10px 0", background: "#f3f4f6", color: "#374151", border: "none", borderRadius: 11, fontWeight: 600, fontSize: 14, cursor: "pointer", marginTop: 10 }}>Continue Shopping</button>
      </div>
    </Modal>
  );
}

function SellerDashboard({ user, products, onAddProduct, onClose }) {
  const [view, setView] = useState("products");
  const myProducts = products.filter(p => p.seller === (user.storeName || user.name));
  const [form, setForm] = useState({ name: "", price: "", category: "smartphones", desc: "", stock: "" });
  const [error, setError] = useState(""), [success, setSuccess] = useState("");
  const inp = { width: "100%", padding: "10px 12px", border: "1.5px solid #e5e7eb", borderRadius: 10, fontSize: 14, marginBottom: 11, boxSizing: "border-box", outline: "none", fontFamily: "inherit" };
  const handleAdd = () => {
    if (!form.name || !form.price || !form.desc || !form.stock) { setError("All fields are required."); return; }
    onAddProduct({ ...form, price: Number(form.price), stock: Number(form.stock), seller: user.storeName || user.name, rating: 0, reviews: 0, id: Date.now() });
    setForm({ name: "", price: "", category: "smartphones", desc: "", stock: "" });
    setError(""); setSuccess("Listed successfully!");
    setTimeout(() => { setSuccess(""); setView("products"); }, 2000);
  };
  return (
    <Modal onClose={onClose}>
      <div style={{ padding: 28 }}>
        <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 18 }}>
          <div><div style={{ fontWeight: 800, fontSize: 20 }}>🏪 Seller Dashboard</div><div style={{ fontSize: 13, color: "#6b7280" }}>{user.storeName || user.name}</div></div>
          <button onClick={onClose} style={{ background: "none", border: "none", cursor: "pointer", fontSize: 22, color: "#9ca3af" }}>×</button>
        </div>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(3,1fr)", gap: 10, marginBottom: 18 }}>
          {[["📦", myProducts.length, "Products"], ["🛒", 0, "Orders"], ["💰", "$0", "Revenue"]].map(([icon, val, label]) => (
            <div key={label} style={{ background: "#f8fafc", borderRadius: 12, padding: "12px 8px", textAlign: "center" }}>
              <div style={{ fontSize: 18 }}>{icon}</div><div style={{ fontWeight: 800, fontSize: 20 }}>{val}</div><div style={{ fontSize: 12, color: "#6b7280" }}>{label}</div>
            </div>
          ))}
        </div>
        <div style={{ display: "flex", gap: 8, marginBottom: 16 }}>
          {["products", "add"].map(v => (
            <button key={v} onClick={() => setView(v)} style={{ padding: "8px 18px", border: "none", borderRadius: 8, fontWeight: 600, fontSize: 13, cursor: "pointer", background: view === v ? "#111" : "#f3f4f6", color: view === v ? "#fff" : "#374151" }}>
              {v === "products" ? "My Products" : "+ List Product"}
            </button>
          ))}
        </div>
        {view === "products" && (myProducts.length === 0
          ? <div style={{ textAlign: "center", color: "#9ca3af", padding: "28px 0" }}>No products yet.</div>
          : myProducts.map(p => (
            <div key={p.id} style={{ display: "flex", alignItems: "center", gap: 12, padding: "12px 0", borderBottom: "1px solid #f3f4f6" }}>
              <div style={{ fontSize: 24 }}>{CATEGORIES.find(c => c.id === p.category)?.icon}</div>
              <div style={{ flex: 1 }}><div style={{ fontWeight: 600, fontSize: 14 }}>{p.name}</div><div style={{ fontSize: 12, color: "#6b7280" }}>Stock: {p.stock}</div></div>
              <div style={{ fontWeight: 700 }}>${p.price.toLocaleString()}</div>
            </div>
          ))
        )}
        {view === "add" && (
          <div>
            <input placeholder="Product Name *" value={form.name} onChange={e => setForm(f => ({ ...f, name: e.target.value }))} style={inp} />
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 10, marginBottom: 11 }}>
              <input placeholder="Price (USD) *" type="number" value={form.price} onChange={e => setForm(f => ({ ...f, price: e.target.value }))} style={{ ...inp, marginBottom: 0 }} />
              <input placeholder="Stock Qty *" type="number" value={form.stock} onChange={e => setForm(f => ({ ...f, stock: e.target.value }))} style={{ ...inp, marginBottom: 0 }} />
            </div>
            <select value={form.category} onChange={e => setForm(f => ({ ...f, category: e.target.value }))} style={inp}>
              {CATEGORIES.map(c => <option key={c.id} value={c.id}>{c.icon} {c.label}</option>)}
            </select>
            <textarea placeholder="Description *" value={form.desc} onChange={e => setForm(f => ({ ...f, desc: e.target.value }))} rows={3} style={{ ...inp, resize: "vertical" }} />
            <div style={{ display: "flex", gap: 10, alignItems: "center", padding: 12, background: "#f9fafb", borderRadius: 10, marginBottom: 11, border: "1.5px dashed #d1d5db", cursor: "pointer" }}>
              <span style={{ fontSize: 22 }}>🖼️</span>
              <div><div style={{ fontWeight: 600, fontSize: 13 }}>Upload Product Image</div><div style={{ fontSize: 12, color: "#9ca3af" }}>PNG, JPG up to 10MB</div></div>
            </div>
            {error && <div style={{ color: "#ef4444", fontSize: 13, marginBottom: 8 }}>{error}</div>}
            {success && <div style={{ color: "#10b981", fontSize: 13, marginBottom: 8 }}>✅ {success}</div>}
            <button onClick={handleAdd} style={{ width: "100%", padding: "12px 0", background: "#111", color: "#fff", border: "none", borderRadius: 11, fontWeight: 700, fontSize: 15, cursor: "pointer" }}>List Product</button>
          </div>
        )}
      </div>
    </Modal>
  );
}

export default function OnlyTech() {
  const [user, setUser] = useState(null);
  const [authModal, setAuthModal] = useState(null);
  const [cart, setCart] = useState([]);
  const [cartOpen, setCartOpen] = useState(false);
  const [sellerOpen, setSellerOpen] = useState(false);
  const [products, setProducts] = useState(SAMPLE_PRODUCTS);
  const [viewProduct, setViewProduct] = useState(null);
  const [activeCategory, setActiveCategory] = useState(null);
  const [search, setSearch] = useState("");
  const [sortBy, setSortBy] = useState("default");
  const [toast, setToast] = useState(null);
  const [checkoutDone, setCheckoutDone] = useState(false);

  const showToast = msg => { setToast(msg); setTimeout(() => setToast(null), 2600); };

  const handleAuth = data => {
    const name = data.name || data.email.split("@")[0];
    setUser({ name, email: data.email, role: data.role, storeName: data.storeName, provider: data.provider });
    setAuthModal(null);
    showToast(`Welcome, ${name}! Signed in as ${data.role}${data.provider === "google" ? " via Google" : ""}.`);
  };

  const handleAddToCart = (product, qty = 1) => {
    setCart(c => {
      const idx = c.findIndex(i => i.id === product.id);
      if (idx > -1) { const nc = [...c]; nc[idx] = { ...nc[idx], qty: (nc[idx].qty || 1) + qty }; return nc; }
      return [...c, { ...product, qty }];
    });
    showToast(`${product.name} added to cart!`);
  };

  const handleCheckout = () => { setCart([]); setCartOpen(false); setCheckoutDone(true); setTimeout(() => setCheckoutDone(false), 4000); };

  let filtered = products.filter(p => {
    const matchCat = !activeCategory || p.category === activeCategory;
    const matchSearch = !search || p.name.toLowerCase().includes(search.toLowerCase()) || p.desc.toLowerCase().includes(search.toLowerCase()) || p.seller.toLowerCase().includes(search.toLowerCase());
    return matchCat && matchSearch;
  });
  if (sortBy === "price_asc") filtered = [...filtered].sort((a, b) => a.price - b.price);
  if (sortBy === "price_desc") filtered = [...filtered].sort((a, b) => b.price - a.price);
  if (sortBy === "rating") filtered = [...filtered].sort((a, b) => b.rating - a.rating);

  const cartCount = cart.reduce((s, i) => s + (i.qty || 1), 0);
  const showHero = !activeCategory && !search;

  return (
    <div style={{ minHeight: "100vh", background: "#f8f9fa", fontFamily: "'Segoe UI', system-ui, sans-serif" }}>

      {/* HEADER */}
      <header style={{ background: "#fff", borderBottom: "1px solid #e5e7eb", position: "sticky", top: 0, zIndex: 200 }}>
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "0 20px", height: 62, display: "flex", alignItems: "center", gap: 14 }}>
          <div onClick={() => { setActiveCategory(null); setSearch(""); }} style={{ display: "flex", alignItems: "center", gap: 8, cursor: "pointer", flexShrink: 0 }}>
            <div style={{ background: "#111", color: "#fff", borderRadius: 9, padding: "5px 10px", fontWeight: 900, fontSize: 15, letterSpacing: "-0.5px" }}>OT</div>
            <span style={{ fontWeight: 800, fontSize: 17, color: "#111" }}>OnlyTech</span>
          </div>
          <div style={{ flex: 1, position: "relative", maxWidth: 480 }}>
            <span style={{ position: "absolute", left: 11, top: "50%", transform: "translateY(-50%)", fontSize: 14 }}>🔍</span>
            <input value={search} onChange={e => setSearch(e.target.value)} placeholder="Search tech products..."
              style={{ width: "100%", padding: "9px 12px 9px 34px", border: "1.5px solid #e5e7eb", borderRadius: 10, fontSize: 14, outline: "none", boxSizing: "border-box", background: "#f9fafb" }} />
          </div>
          <div style={{ display: "flex", gap: 8, alignItems: "center", marginLeft: "auto", flexShrink: 0 }}>
            {!user ? (<>
              <button onClick={() => setAuthModal("signin")} style={{ padding: "8px 15px", border: "1.5px solid #e5e7eb", borderRadius: 9, background: "#fff", fontWeight: 600, fontSize: 13, cursor: "pointer", color: "#374151" }}>Sign In</button>
              <button onClick={() => setAuthModal("signup")} style={{ padding: "8px 15px", border: "none", borderRadius: 9, background: "#111", fontWeight: 600, fontSize: 13, cursor: "pointer", color: "#fff" }}>Sign Up</button>
            </>) : (<>
              <div style={{ fontSize: 13, color: "#6b7280", display: "flex", alignItems: "center", gap: 5 }}>
                {user.provider === "google" && <svg width="14" height="14" viewBox="0 0 48 48"><path fill="#FFC107" d="M43.6 20H24v8h11.3C33.7 33.1 29.3 36 24 36c-6.6 0-12-5.4-12-12s5.4-12 12-12c3.1 0 5.8 1.1 7.9 3l5.7-5.7C34.1 6.5 29.3 4 24 4 12.9 4 4 12.9 4 24s8.9 20 20 20c11 0 19.7-8 19.7-20 0-1.3-.1-2.7-.1-4z"/><path fill="#FF3D00" d="M6.3 14.7l6.6 4.8C14.6 15.1 18.9 12 24 12c3.1 0 5.8 1.1 7.9 3l5.7-5.7C34.1 6.5 29.3 4 24 4 16.3 4 9.7 8.4 6.3 14.7z"/><path fill="#4CAF50" d="M24 44c5.2 0 9.9-1.9 13.5-5.1l-6.3-5.1C29.4 35.6 26.8 36 24 36c-5.2 0-9.6-2.9-11.3-7.1l-6.6 4.8C9.8 39.7 16.4 44 24 44z"/><path fill="#1976D2" d="M43.6 20H24v8h11.3c-.8 2.2-2.3 4.1-4.2 5.5l6.3 5.1C41.3 35.2 44 30 44 24c0-1.3-.1-2.7-.4-4z"/></svg>}
                Hi, <b style={{ color: "#111" }}>{user.name}</b>
                <span style={{ background: user.role === "seller" ? "#fef3c7" : "#dbeafe", color: user.role === "seller" ? "#92400e" : "#1e40af", padding: "2px 7px", borderRadius: 20, fontSize: 11, fontWeight: 700 }}>{user.role}</span>
              </div>
              {user.role === "seller" && <button onClick={() => setSellerOpen(true)} style={{ padding: "7px 12px", border: "1.5px solid #e5e7eb", borderRadius: 8, background: "#fff", fontWeight: 600, fontSize: 12, cursor: "pointer" }}>Dashboard</button>}
              <button onClick={() => setUser(null)} style={{ padding: "7px 11px", border: "1.5px solid #fecaca", borderRadius: 8, background: "#fff", fontWeight: 600, fontSize: 12, cursor: "pointer", color: "#ef4444" }}>Sign Out</button>
            </>)}
            {user?.role !== "seller" && (
              <button onClick={() => user ? setCartOpen(true) : setAuthModal("signin")} style={{ padding: "8px 13px", border: "none", borderRadius: 9, background: "#111", color: "#fff", fontWeight: 700, fontSize: 14, cursor: "pointer", display: "flex", alignItems: "center", gap: 4 }}>
                🛒{cartCount > 0 && <span style={{ background: "#ef4444", color: "#fff", borderRadius: "50%", minWidth: 18, height: 18, fontSize: 10, fontWeight: 800, display: "inline-flex", alignItems: "center", justifyContent: "center", padding: "0 3px" }}>{cartCount}</span>}
              </button>
            )}
          </div>
        </div>
      </header>

      {/* HERO */}
      {showHero && (
        <div style={{ position: "relative", background: "#060913", color: "#fff", height: 490, overflow: "hidden" }}>
          <Hero3D />
          <div style={{ position: "relative", zIndex: 10, height: "100%", display: "flex", flexDirection: "column", alignItems: "center", justifyContent: "center", textAlign: "center", padding: "0 24px", pointerEvents: "none" }}>
            <div style={{ fontSize: 11, fontWeight: 700, color: "#60a5fa", letterSpacing: "0.2em", textTransform: "uppercase", marginBottom: 14, opacity: 0.9 }}>The Ultimate Tech Marketplace</div>
            <h1 style={{ fontSize: "clamp(38px, 6vw, 70px)", fontWeight: 900, margin: "0 0 14px", lineHeight: 1.04, letterSpacing: "-2.5px", background: "linear-gradient(130deg,#fff 20%,#93c5fd 60%,#a78bfa 100%)", WebkitBackgroundClip: "text", WebkitTextFillColor: "transparent", backgroundClip: "text" }}>
              Everything Tech.<br />Only Tech.
            </h1>
            <p style={{ fontSize: 16, color: "#94a3b8", margin: "0 0 30px", lineHeight: 1.7, maxWidth: 460 }}>Smartphones, laptops, audio, gaming, cameras & more — from trusted sellers worldwide.</p>
            <button onClick={() => document.getElementById("products-section")?.scrollIntoView({ behavior: "smooth" })}
              style={{ background: "#3b82f6", color: "#fff", border: "none", borderRadius: 13, padding: "14px 34px", fontWeight: 700, fontSize: 16, cursor: "pointer", pointerEvents: "all", boxShadow: "0 0 36px rgba(59,130,246,0.45)", transition: "transform 0.15s, box-shadow 0.15s" }}
              onMouseEnter={e => { e.currentTarget.style.transform = "translateY(-2px) scale(1.02)"; e.currentTarget.style.boxShadow = "0 6px 48px rgba(59,130,246,0.65)"; }}
              onMouseLeave={e => { e.currentTarget.style.transform = "none"; e.currentTarget.style.boxShadow = "0 0 36px rgba(59,130,246,0.45)"; }}>
              Shop Now →
            </button>
          </div>
          <div style={{ position: "absolute", bottom: 0, left: 0, right: 0, height: 90, background: "linear-gradient(to bottom, transparent, #f8f9fa)", zIndex: 5 }} />
        </div>
      )}

      {/* CATEGORY BAR */}
      <div style={{ background: "#fff", borderBottom: "1px solid #f1f3f5", position: "sticky", top: 62, zIndex: 100 }}>
        <div style={{ maxWidth: 1280, margin: "0 auto", padding: "0 20px" }}>
          <div style={{ display: "flex", gap: 4, overflowX: "auto", padding: "10px 0", scrollbarWidth: "none" }}>
            <button onClick={() => setActiveCategory(null)} style={{ padding: "7px 15px", borderRadius: 20, border: "none", fontWeight: 600, fontSize: 13, cursor: "pointer", whiteSpace: "nowrap", background: !activeCategory ? "#111" : "#f3f4f6", color: !activeCategory ? "#fff" : "#374151" }}>All</button>
            {CATEGORIES.map(c => (
              <button key={c.id} onClick={() => setActiveCategory(c.id === activeCategory ? null : c.id)} style={{ padding: "7px 15px", borderRadius: 20, border: "none", fontWeight: 600, fontSize: 13, cursor: "pointer", whiteSpace: "nowrap", background: activeCategory === c.id ? CATEGORY_COLORS[c.id] : "#f3f4f6", color: activeCategory === c.id ? "#fff" : "#374151", transition: "all 0.15s" }}>
                {c.icon} {c.label}
              </button>
            ))}
          </div>
        </div>
      </div>

      {/* PRODUCTS */}
      <div id="products-section" style={{ maxWidth: 1280, margin: "0 auto", padding: "26px 20px" }}>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 18, flexWrap: "wrap", gap: 10 }}>
          <div style={{ fontWeight: 700, fontSize: 18, color: "#111" }}>
            {activeCategory ? `${CATEGORIES.find(c => c.id === activeCategory)?.icon} ${CATEGORIES.find(c => c.id === activeCategory)?.label}` : search ? `Results for "${search}"` : "All Products"}
            <span style={{ fontWeight: 400, fontSize: 14, color: "#6b7280", marginLeft: 6 }}>({filtered.length})</span>
          </div>
          <select value={sortBy} onChange={e => setSortBy(e.target.value)} style={{ padding: "8px 13px", border: "1.5px solid #e5e7eb", borderRadius: 8, fontSize: 13, fontWeight: 600, outline: "none", cursor: "pointer" }}>
            <option value="default">Sort: Featured</option>
            <option value="price_asc">Price: Low → High</option>
            <option value="price_desc">Price: High → Low</option>
            <option value="rating">Top Rated</option>
          </select>
        </div>
        {filtered.length === 0 ? (
          <div style={{ textAlign: "center", padding: "80px 0", color: "#9ca3af" }}>
            <div style={{ fontSize: 46, marginBottom: 12 }}>🔍</div>
            <div style={{ fontWeight: 600, fontSize: 18 }}>No products found</div>
          </div>
        ) : (
          <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fill, minmax(235px, 1fr))", gap: 18 }}>
            {filtered.map(p => (
              <ProductCard key={p.id} product={p}
                onAddToCart={() => { if (!user) { setAuthModal("signin"); return; } if (user.role === "seller") { showToast("Sellers cannot purchase products."); return; } handleAddToCart(p); }}
                onView={setViewProduct} />
            ))}
          </div>
        )}
      </div>

      {/* FOOTER */}
      <footer style={{ background: "#060913", color: "#fff", padding: "48px 24px 24px", marginTop: 48 }}>
        <div style={{ maxWidth: 1280, margin: "0 auto" }}>
          <div style={{ display: "grid", gridTemplateColumns: "repeat(auto-fit, minmax(190px, 1fr))", gap: 32, marginBottom: 40 }}>
            <div>
              <div style={{ fontWeight: 900, fontSize: 22, marginBottom: 10 }}>OnlyTech</div>
              <div style={{ fontSize: 14, color: "#9ca3af", lineHeight: 1.7 }}>Your one-stop tech marketplace. Find the best gadgets from trusted sellers worldwide.</div>
            </div>
            <div>
              <div style={{ fontWeight: 700, marginBottom: 12 }}>Categories</div>
              {CATEGORIES.slice(0, 4).map(c => <div key={c.id} onClick={() => setActiveCategory(c.id)} style={{ fontSize: 14, color: "#9ca3af", marginBottom: 8, cursor: "pointer" }}>{c.icon} {c.label}</div>)}
            </div>
            <div>
              <div style={{ fontWeight: 700, marginBottom: 12 }}>Sell on OnlyTech</div>
              <div style={{ fontSize: 14, color: "#9ca3af", lineHeight: 1.9 }}>
                <div>📦 List unlimited products</div><div>📊 Seller dashboard</div><div>💰 Competitive fees</div>
                <div onClick={() => setAuthModal("signup")} style={{ marginTop: 10, cursor: "pointer", color: "#60a5fa", fontWeight: 600 }}>Start Selling →</div>
              </div>
            </div>
            <div>
              <div style={{ fontWeight: 700, marginBottom: 12 }}>Support</div>
              <div style={{ fontSize: 14, color: "#9ca3af", lineHeight: 1.9 }}>
                <div>📧 help@onlytech.com</div><div>📞 1-800-ONLY-TECH</div><div>💬 Live chat 24/7</div>
              </div>
            </div>
          </div>
          <div style={{ borderTop: "1px solid #1f2937", paddingTop: 18, display: "flex", justifyContent: "space-between", flexWrap: "wrap", gap: 10 }}>
            <div style={{ fontSize: 13, color: "#4b5563" }}>© 2025 OnlyTech. All rights reserved.</div>
            <div style={{ fontSize: 13, color: "#4b5563" }}>🔒 Secure · 🚚 Fast shipping · ↩️ Easy returns</div>
          </div>
        </div>
      </footer>

      {/* MODALS */}
      {authModal && <AuthModal mode={authModal} onClose={() => setAuthModal(null)} onAuth={handleAuth} />}
      {cartOpen && <CartModal cart={cart} onClose={() => setCartOpen(false)} onRemove={i => setCart(c => c.filter((_, idx) => idx !== i))} onCheckout={handleCheckout} />}
      {viewProduct && <ProductDetailModal product={viewProduct} onClose={() => setViewProduct(null)} onAddToCart={handleAddToCart} isLoggedIn={!!user && user.role === "buyer"} onLoginPrompt={() => { setViewProduct(null); setAuthModal("signin"); }} />}
      {sellerOpen && user?.role === "seller" && <SellerDashboard user={user} products={products} onAddProduct={p => setProducts(ps => [...ps, p])} onClose={() => setSellerOpen(false)} />}

      {/* TOAST */}
      {toast && (
        <div style={{ position: "fixed", bottom: 26, left: "50%", transform: "translateX(-50%)", background: "#111", color: "#fff", padding: "12px 22px", borderRadius: 12, fontWeight: 600, fontSize: 14, zIndex: 3000, boxShadow: "0 8px 32px rgba(0,0,0,0.25)", whiteSpace: "nowrap" }}>
          {toast}
        </div>
      )}

      {/* ORDER DONE */}
      {checkoutDone && (
        <div style={{ position: "fixed", inset: 0, background: "rgba(0,0,0,0.55)", zIndex: 3000, display: "flex", alignItems: "center", justifyContent: "center" }}>
          <div style={{ background: "#fff", borderRadius: 24, padding: 44, textAlign: "center", maxWidth: 340, width: "90%" }}>
            <div style={{ fontSize: 60, marginBottom: 14 }}>🎉</div>
            <div style={{ fontWeight: 800, fontSize: 22, marginBottom: 8 }}>Order Placed!</div>
            <div style={{ color: "#6b7280", fontSize: 14, lineHeight: 1.6 }}>Your order is confirmed. Thank you for shopping at OnlyTech!</div>
          </div>
        </div>
      )}
    </div>
  );
}