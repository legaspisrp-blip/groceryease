import { useState, useEffect, useRef } from "react";
import {
  ShoppingCart, Package, BarChart2, QrCode, LayoutDashboard,
  Plus, Search, AlertTriangle, Check, Edit3, Trash2, X, Camera,
  DollarSign, RefreshCw, Settings, Zap, Bell, Tag, Calendar,
  ChevronDown, ArrowRight, Boxes, TrendingUp, ShoppingBag
} from "lucide-react";
import {
  BarChart, Bar, XAxis, YAxis, CartesianGrid, Tooltip,
  ResponsiveContainer, PieChart, Pie, Cell, Legend
} from "recharts";

// ─── CONSTANTS ──────────────────────────────────────────────────────────────
const CUR = "₱";
const CATS = ["Produce","Dairy","Meat & Seafood","Beverages","Snacks","Pantry","Frozen","Personal Care","Household","Baby & Kids","Other"];
const UNITS = ["pcs","kg","g","liter","ml","bottle","box","bag","can","pack","loaf","dozen","bundle","sachet","tube","roll","set"];
const EMOJI = {"Produce":"🥦","Dairy":"🥛","Meat & Seafood":"🥩","Beverages":"🧃","Snacks":"🍪","Pantry":"🫙","Frozen":"🧊","Personal Care":"🧴","Household":"🏠","Baby & Kids":"👶","Other":"📦"};
const PIE_COLORS = ["#2d6a4f","#52b788","#f4a261","#e9c46a","#264653","#e76f51","#a8c5a0","#95d5b2","#1b4332","#40916c","#b7e4c7"];

// ─── HELPERS ────────────────────────────────────────────────────────────────
const uid = () => Date.now().toString(36) + Math.random().toString(36).slice(2);
const now = () => new Date().toISOString();
const fmt = n => Number(n).toLocaleString("en-PH");
const fmtDate = d => d ? new Date(d).toLocaleDateString("en-PH", {month:"short",day:"numeric",year:"numeric"}) : "—";

const stockStatus = p => p.currentStock === 0 ? "out" : p.currentStock < p.minStock ? "low" : "good";
const STATUS_CFG = {
  out:  { label:"Out of Stock", color:"#dc2626", bg:"rgba(220,38,38,0.08)",  border:"#fecaca" },
  low:  { label:"Low Stock",    color:"#ea580c", bg:"rgba(234,88,12,0.08)",  border:"#fed7aa" },
  good: { label:"In Stock",     color:"#16a34a", bg:"rgba(22,163,74,0.08)",  border:"#bbf7d0" },
};
const daysLeft = d => { if (!d) return null; return Math.ceil((new Date(d) - new Date().setHours(0,0,0,0)) / 86400000); };

// ─── SEED DATA ───────────────────────────────────────────────────────────────
const SEED = [
  { id:uid(), name:"Whole Milk",          category:"Dairy",          currentStock:1,   minStock:3,  unit:"liter",  price:85,  expiryDate:"2026-06-10", barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Eggs (Large)",         category:"Dairy",          currentStock:6,   minStock:12, unit:"pcs",    price:12,  expiryDate:"2026-06-15", barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"White Rice (5kg)",     category:"Pantry",         currentStock:3,   minStock:5,  unit:"kg",     price:55,  expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Chicken Breast",       category:"Meat & Seafood", currentStock:0,   minStock:1,  unit:"kg",     price:280, expiryDate:"",           barcode:"", notes:"Boneless preferred", lastUpdated:now() },
  { id:uid(), name:"Tomatoes",             category:"Produce",        currentStock:5,   minStock:4,  unit:"pcs",    price:15,  expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Mineral Water",        category:"Beverages",      currentStock:2,   minStock:6,  unit:"bottle", price:25,  expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Tasty Bread",          category:"Pantry",         currentStock:0,   minStock:1,  unit:"loaf",   price:65,  expiryDate:"2026-05-30", barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Shampoo",             category:"Personal Care",   currentStock:1,   minStock:2,  unit:"bottle", price:180, expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Cooking Oil",          category:"Pantry",         currentStock:0.5, minStock:2,  unit:"liter",  price:120, expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Bananas",             category:"Produce",        currentStock:8,   minStock:6,  unit:"pcs",    price:8,   expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Soy Sauce",           category:"Pantry",         currentStock:0,   minStock:1,  unit:"bottle", price:42,  expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Dishwashing Liquid",  category:"Household",      currentStock:1,   minStock:2,  unit:"bottle", price:75,  expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Ground Pork",         category:"Meat & Seafood", currentStock:0,   minStock:0.5,unit:"kg",     price:240, expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Canned Sardines",     category:"Pantry",         currentStock:4,   minStock:6,  unit:"can",    price:28,  expiryDate:"2027-01-01", barcode:"", notes:"", lastUpdated:now() },
  { id:uid(), name:"Laundry Detergent",   category:"Household",      currentStock:0,   minStock:1,  unit:"kg",     price:155, expiryDate:"",           barcode:"", notes:"", lastUpdated:now() },
];

// ─── SCANNER PAGE (defined outside App to prevent re-mount) ──────────────────
function ScannerPage({ products, onUpdateStock, onEdit, onNewProduct, onToast }) {
  const videoRef = useRef(null);
  const streamRef = useRef(null);
  const [scanning, setScanning] = useState(false);
  const [scanned, setScanned] = useState("");
  const [manual, setManual] = useState("");
  const [found, setFound] = useState(null);
  const [notFound, setNotFound] = useState(false);
  const [camErr, setCamErr] = useState("");
  const [hasBD, setHasBD] = useState(false);

  useEffect(() => {
    setHasBD("BarcodeDetector" in window);
    return () => stopCam();
  }, []);

  const stopCam = () => {
    if (streamRef.current) { streamRef.current.getTracks().forEach(t => t.stop()); streamRef.current = null; }
    setScanning(false);
  };

  const startCam = async () => {
    setCamErr(""); setScanned(""); setFound(null); setNotFound(false);
    try {
      const stream = await navigator.mediaDevices.getUserMedia({ video: { facingMode: "environment", width: { ideal: 1280 } } });
      streamRef.current = stream;
      if (videoRef.current) videoRef.current.srcObject = stream;
      setScanning(true);
      if ("BarcodeDetector" in window) {
        const bd = new window.BarcodeDetector({ formats: ["qr_code","ean_13","ean_8","code_128","code_39","upc_a","upc_e","itf"] });
        const scan = async () => {
          if (!streamRef.current) return;
          try {
            if (videoRef.current && videoRef.current.readyState >= 2) {
              const codes = await bd.detect(videoRef.current);
              if (codes.length > 0) {
                const code = codes[0].rawValue;
                stopCam();
                handleResult(code);
                return;
              }
            }
          } catch {}
          if (streamRef.current) requestAnimationFrame(scan);
        };
        videoRef.current.onloadeddata = () => requestAnimationFrame(scan);
      }
    } catch {
      setCamErr("Camera access denied. Enable camera permissions or use manual search below.");
    }
  };

  const handleResult = code => {
    setScanned(code);
    const p = products.find(x => x.barcode === code);
    if (p) { setFound(p); setNotFound(false); }
    else { setFound(null); setNotFound(true); }
  };

  const manualSearch = () => {
    if (!manual.trim()) return;
    const q = manual.toLowerCase();
    const p = products.find(x => x.barcode === manual.trim() || x.name.toLowerCase().includes(q));
    handleResult(manual.trim());
    if (p) setFound(p);
    else { setFound(null); setNotFound(true); setScanned(manual.trim()); }
  };

  return (
    <div style={styles.page}>
      <div style={styles.pageHeader}>
        <div style={styles.pageTitle}>QR / Barcode Scanner</div>
        <div style={{ color:"#95d5b2", fontSize:12, marginTop:3 }}>Scan a product barcode or search by name</div>
      </div>
      <div style={{ padding:"16px 16px 100px" }}>
        {/* Camera Viewport */}
        <div style={{ background:"#0d1f16", borderRadius:20, overflow:"hidden", marginBottom:14, position:"relative", aspectRatio:"4/3", border:"1px solid #1b4332" }}>
          <video ref={videoRef} autoPlay playsInline muted style={{ width:"100%", height:"100%", objectFit:"cover", display:scanning?"block":"none" }} />
          {!scanning && (
            <div style={{ position:"absolute", inset:0, display:"flex", flexDirection:"column", alignItems:"center", justifyContent:"center", gap:12 }}>
              <div style={{ background:"rgba(255,255,255,0.07)", borderRadius:16, padding:20, border:"2px dashed rgba(255,255,255,0.2)" }}>
                <QrCode size={44} color="rgba(255,255,255,0.35)" />
              </div>
              <span style={{ color:"rgba(255,255,255,0.4)", fontSize:13 }}>Tap "Start Camera" to scan</span>
            </div>
          )}
          {scanning && (
            <div style={{ position:"absolute", inset:0, display:"flex", alignItems:"center", justifyContent:"center", pointerEvents:"none" }}>
              <div style={{ width:180, height:180, border:"2.5px solid #f4a261", borderRadius:14, boxShadow:"0 0 0 9999px rgba(0,0,0,0.45)" }} />
              <div style={{ position:"absolute", bottom:20, left:"50%", transform:"translateX(-50%)", background:"rgba(0,0,0,0.6)", color:"white", borderRadius:20, padding:"6px 14px", fontSize:12, fontWeight:600, backdropFilter:"blur(4px)" }}>
                Scanning…
              </div>
            </div>
          )}
        </div>

        {!hasBD && scanning && (
          <div style={{ background:"rgba(234,179,8,0.1)", border:"1px solid rgba(234,179,8,0.3)", borderRadius:12, padding:"10px 14px", marginBottom:12, fontSize:12, color:"#854d0e" }}>
            ⚠️ Your browser doesn't support auto-detection. Use manual search below.
          </div>
        )}
        {camErr && <div style={{ background:"rgba(220,38,38,0.08)", border:"1px solid #fecaca", borderRadius:12, padding:"10px 14px", marginBottom:12, fontSize:12, color:"#dc2626" }}>{camErr}</div>}

        <button onClick={scanning ? stopCam : startCam} style={{ ...styles.btnPrimary, width:"100%", marginBottom:12, justifyContent:"center", gap:8 }}>
          <Camera size={17} /> {scanning ? "Stop Camera" : "Start Camera"}
        </button>

        {/* Manual Search */}
        <div style={styles.card}>
          <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:10 }}>Manual Search</div>
          <div style={{ display:"flex", gap:8 }}>
            <input value={manual} onChange={e=>setManual(e.target.value)} onKeyDown={e=>e.key==="Enter"&&manualSearch()}
              placeholder="Barcode number or product name…"
              style={{ ...styles.input, flex:1 }} />
            <button onClick={manualSearch} style={styles.btnSecondary}>Search</button>
          </div>
        </div>

        {/* Result */}
        {(found || notFound) && (
          <div style={{ ...styles.card, marginTop:12 }}>
            {scanned && <div style={{ fontSize:11, color:"#9ca3af", marginBottom:8 }}>Code: <strong>{scanned}</strong></div>}
            {found ? (
              <>
                <div style={{ display:"flex", alignItems:"center", gap:12, marginBottom:14 }}>
                  <span style={{ fontSize:36 }}>{EMOJI[found.category]||"📦"}</span>
                  <div style={{ flex:1 }}>
                    <div style={{ fontWeight:700, fontSize:16, color:"#1b2d23" }}>{found.name}</div>
                    <div style={{ fontSize:12, color:"#6b7c73" }}>{found.category} · {CUR}{found.price}/{found.unit}</div>
                    <div style={{ fontSize:12, fontWeight:700, color:STATUS_CFG[stockStatus(found)].color, marginTop:2 }}>
                      {STATUS_CFG[stockStatus(found)].label} — {found.currentStock} {found.unit} left
                    </div>
                  </div>
                </div>
                <div style={{ display:"flex", gap:8 }}>
                  <button onClick={()=>{ onUpdateStock(found.id,1); onToast(`${found.name} stock +1`); }}
                    style={{ ...styles.btnPrimary, flex:1, justifyContent:"center" }}>+ Add Stock</button>
                  <button onClick={()=>onEdit(found)} style={{ ...styles.btnOrange, flex:1, justifyContent:"center" }}>Edit</button>
                </div>
              </>
            ) : (
              <div style={{ textAlign:"center", padding:"12px 0" }}>
                <div style={{ fontSize:32, marginBottom:8 }}>🔍</div>
                <div style={{ fontWeight:600, color:"#1b2d23", marginBottom:4 }}>No product found</div>
                <div style={{ fontSize:12, color:"#6b7c73", marginBottom:14 }}>Would you like to add this as a new product?</div>
                <button onClick={()=>onNewProduct(scanned)} style={{ ...styles.btnPrimary, display:"inline-flex", justifyContent:"center" }}>
                  <Plus size={15} /> Add New Product
                </button>
              </div>
            )}
          </div>
        )}
      </div>
    </div>
  );
}

// ─── PRODUCT MODAL ────────────────────────────────────────────────────────────
function ProductModal({ editProduct, initialBarcode, onSave, onClose, onToast }) {
  const blank = { name:"", category:"Pantry", currentStock:1, minStock:2, unit:"pcs", price:0, expiryDate:"", barcode:initialBarcode||"", notes:"" };
  const [form, setForm] = useState(editProduct ? { ...editProduct } : blank);
  const set = (k,v) => setForm(f=>({...f,[k]:v}));

  const submit = () => {
    if (!form.name.trim()) return onToast("Product name is required","error");
    if (form.price < 0) return onToast("Price must be positive","error");
    if (form.minStock < 0) return onToast("Min stock must be positive","error");
    onSave(form);
  };

  return (
    <div style={styles.overlay} onClick={e=>e.target===e.currentTarget&&onClose()}>
      <div style={styles.sheet}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:18 }}>
          <div style={{ fontFamily:"Syne,sans-serif", fontSize:18, fontWeight:700, color:"#1b2d23" }}>
            {editProduct ? "Edit Product" : "Add Product"}
          </div>
          <button onClick={onClose} style={{ background:"#f3f4f6", border:"none", borderRadius:10, padding:8, cursor:"pointer" }}>
            <X size={17} color="#374151" />
          </button>
        </div>

        <div style={{ display:"flex", flexDirection:"column", gap:13 }}>
          <Field label="Product Name *">
            <input value={form.name} onChange={e=>set("name",e.target.value)} placeholder="e.g. Whole Milk" style={styles.input} />
          </Field>
          <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10 }}>
            <Field label={`Price (${CUR}) *`}>
              <input value={form.price} onChange={e=>set("price",parseFloat(e.target.value)||0)} type="number" min="0" step="0.5" style={styles.input} />
            </Field>
            <Field label="Unit">
              <select value={form.unit} onChange={e=>set("unit",e.target.value)} style={styles.select}>
                {UNITS.map(u=><option key={u}>{u}</option>)}
              </select>
            </Field>
          </div>
          <Field label="Category">
            <select value={form.category} onChange={e=>set("category",e.target.value)} style={styles.select}>
              {CATS.map(c=><option key={c}>{c}</option>)}
            </select>
          </Field>
          <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10 }}>
            <Field label="Current Stock">
              <input value={form.currentStock} onChange={e=>set("currentStock",parseFloat(e.target.value)||0)} type="number" min="0" step="0.5" style={styles.input} />
            </Field>
            <Field label="Min Stock (alert)">
              <input value={form.minStock} onChange={e=>set("minStock",parseFloat(e.target.value)||0)} type="number" min="0" step="0.5" style={styles.input} />
            </Field>
          </div>
          <Field label="Expiry Date (optional)">
            <input value={form.expiryDate} onChange={e=>set("expiryDate",e.target.value)} type="date" style={styles.input} />
          </Field>
          <Field label="Barcode (optional)">
            <input value={form.barcode} onChange={e=>set("barcode",e.target.value)} placeholder="Scan or type barcode" style={styles.input} />
          </Field>
          <Field label="Notes (optional)">
            <textarea value={form.notes} onChange={e=>set("notes",e.target.value)} placeholder="Brand, store, preferences…" rows={2}
              style={{ ...styles.input, resize:"none" }} />
          </Field>
          <button onClick={submit} style={{ ...styles.btnPrimary, justifyContent:"center", padding:"15px", fontSize:15, fontWeight:700, marginTop:4 }}>
            {editProduct ? "Save Changes" : "Add Product"}
          </button>
        </div>
      </div>
    </div>
  );
}

function Field({ label, children }) {
  return (
    <div>
      <div style={{ fontSize:12, fontWeight:600, color:"#6b7c73", marginBottom:5 }}>{label}</div>
      {children}
    </div>
  );
}

// ─── SHARED STYLES ────────────────────────────────────────────────────────────
const styles = {
  page: { paddingBottom:100 },
  pageHeader: { background:"linear-gradient(135deg,#1b4332 0%,#2d6a4f 70%,#40916c 100%)", padding:"20px 16px 18px", position:"relative", overflow:"hidden" },
  pageTitle: { fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:700, color:"white" },
  card: { background:"white", borderRadius:16, padding:"14px", boxShadow:"0 1px 10px rgba(0,0,0,0.07)", border:"1px solid rgba(0,0,0,0.05)" },
  input: { width:"100%", padding:"11px 12px", border:"1px solid #e5e7eb", borderRadius:11, fontSize:14, outline:"none", boxSizing:"border-box", fontFamily:"Plus Jakarta Sans,sans-serif", background:"white", color:"#111827" },
  select: { width:"100%", padding:"11px 12px", border:"1px solid #e5e7eb", borderRadius:11, fontSize:14, outline:"none", background:"white", fontFamily:"Plus Jakarta Sans,sans-serif", color:"#111827", boxSizing:"border-box" },
  btnPrimary: { background:"#2d6a4f", border:"none", borderRadius:12, padding:"12px 18px", color:"white", fontWeight:700, fontSize:14, cursor:"pointer", display:"flex", alignItems:"center", fontFamily:"Plus Jakarta Sans,sans-serif" },
  btnSecondary: { background:"#f3f4f6", border:"none", borderRadius:11, padding:"11px 14px", fontWeight:600, fontSize:13, cursor:"pointer", fontFamily:"Plus Jakarta Sans,sans-serif", color:"#374151" },
  btnOrange: { background:"#f4a261", border:"none", borderRadius:12, padding:"12px 18px", color:"white", fontWeight:700, fontSize:14, cursor:"pointer", display:"flex", alignItems:"center", fontFamily:"Plus Jakarta Sans,sans-serif" },
  btnDanger: { background:"#fef2f2", border:"1px solid #fecaca", borderRadius:12, padding:"12px 18px", color:"#dc2626", fontWeight:700, fontSize:14, cursor:"pointer", fontFamily:"Plus Jakarta Sans,sans-serif" },
  overlay: { position:"fixed", inset:0, background:"rgba(0,0,0,0.55)", zIndex:1000, display:"flex", alignItems:"flex-end", justifyContent:"center" },
  sheet: { background:"white", borderRadius:"22px 22px 0 0", width:"100%", maxWidth:480, maxHeight:"92vh", overflowY:"auto", padding:"22px 18px 48px" },
};

// ─── MAIN APP ─────────────────────────────────────────────────────────────────
export default function GrocerEase() {
  const [page, setPage] = useState("dashboard");
  const [products, setProducts] = useState([]);
  const [budget, setBudget] = useState(5000);
  const [shopList, setShopList] = useState([]);
  const [checked, setChecked] = useState(new Set());
  const [search, setSearch] = useState("");
  const [catFilter, setCatFilter] = useState("All");
  const [sortBy, setSortBy] = useState("status");
  const [modal, setModal] = useState(null); // null | "add" | "edit" | {barcode}
  const [editProd, setEditProd] = useState(null);
  const [deleteId, setDeleteId] = useState(null);
  const [showSettings, setShowSettings] = useState(false);
  const [loaded, setLoaded] = useState(false);
  const [toast, setToast] = useState(null);
  const [spent, setSpent] = useState(0);

  // ── Storage Load ──
  useEffect(() => {
    (async () => {
      try {
        const p = await window.storage.get("ge-products");
        const b = await window.storage.get("ge-budget");
        const sl = await window.storage.get("ge-shoplist");
        const ci = await window.storage.get("ge-checked");
        const sp = await window.storage.get("ge-spent");
        if (p) setProducts(JSON.parse(p.value)); else setProducts(SEED);
        if (b) setBudget(JSON.parse(b.value));
        if (sl) setShopList(JSON.parse(sl.value));
        if (ci) setChecked(new Set(JSON.parse(ci.value)));
        if (sp) setSpent(JSON.parse(sp.value));
      } catch { setProducts(SEED); }
      setLoaded(true);
    })();
  }, []);

  // ── Storage Save ──
  useEffect(() => { if (loaded) window.storage.set("ge-products", JSON.stringify(products)).catch(()=>{}); }, [products, loaded]);
  useEffect(() => { if (loaded) window.storage.set("ge-budget", JSON.stringify(budget)).catch(()=>{}); }, [budget, loaded]);
  useEffect(() => { if (loaded) window.storage.set("ge-shoplist", JSON.stringify(shopList)).catch(()=>{}); }, [shopList, loaded]);
  useEffect(() => { if (loaded) window.storage.set("ge-checked", JSON.stringify([...checked])).catch(()=>{}); }, [checked, loaded]);
  useEffect(() => { if (loaded) window.storage.set("ge-spent", JSON.stringify(spent)).catch(()=>{}); }, [spent, loaded]);

  const showToast = (msg, type="success") => { setToast({msg,type}); setTimeout(()=>setToast(null),2800); };

  // ── Product Handlers ──
  const saveProduct = data => {
    if (editProd) {
      setProducts(p => p.map(x => x.id===data.id ? {...data, lastUpdated:now()} : x));
      showToast("Product updated ✓");
    } else {
      setProducts(p => [...p, {...data, id:uid(), lastUpdated:now()}]);
      showToast("Product added ✓");
    }
    setModal(null); setEditProd(null);
  };

  const deleteProduct = id => {
    setProducts(p => p.filter(x => x.id!==id));
    setShopList(s => s.filter(x => x.productId!==id));
    setDeleteId(null); showToast("Product deleted");
  };

  const updateStock = (id, delta) => {
    setProducts(p => p.map(x => x.id===id
      ? {...x, currentStock: Math.max(0, Math.round((x.currentStock+delta)*10)/10), lastUpdated:now()}
      : x));
  };

  const openEdit = product => { setEditProd(product); setModal("edit"); };
  const openAdd  = barcode => { setEditProd(null); setModal(barcode ? {barcode} : "add"); };

  // ── Shopping List Handlers ──
  const generateList = () => {
    const items = products
      .filter(p => stockStatus(p) !== "good")
      .map(p => ({ productId:p.id, name:p.name, category:p.category, unit:p.unit, price:p.price, quantity: Math.max(1, Math.ceil(p.minStock - p.currentStock)) }));
    setShopList(items); setChecked(new Set()); setPage("shopping");
    showToast(`${items.length} items added to shopping list`);
  };

  const addToList = product => {
    const ex = shopList.find(i => i.productId===product.id);
    if (ex) { setShopList(s => s.map(i => i.productId===product.id ? {...i, quantity:i.quantity+1} : i)); }
    else setShopList(s => [...s, {productId:product.id, name:product.name, category:product.category, unit:product.unit, price:product.price, quantity:1}]);
    showToast(`${product.name} added to list`);
  };

  const removeFromList = id => {
    setShopList(s => s.filter(i => i.productId!==id));
    setChecked(c => { const n=new Set(c); n.delete(id); return n; });
  };

  const toggleCheck = id => setChecked(c => { const n=new Set(c); n.has(id)?n.delete(id):n.add(id); return n; });

  const markBought = () => {
    const items = shopList.filter(i => checked.has(i.productId));
    const totalPaid = items.reduce((s,i)=>s+i.price*i.quantity,0);
    items.forEach(item => {
      setProducts(p => p.map(x => x.id===item.productId
        ? {...x, currentStock:Math.max(x.minStock, x.currentStock+item.quantity), lastUpdated:now()}
        : x));
    });
    setShopList(s => s.filter(i => !checked.has(i.productId)));
    setChecked(new Set());
    setSpent(sp => sp + totalPaid);
    showToast(`Stock updated! Spent ${CUR}${fmt(totalPaid)}`);
  };

  // ── Computed ──
  const lowCount = products.filter(p => stockStatus(p)==="low").length;
  const outCount = products.filter(p => stockStatus(p)==="out").length;
  const expiringProds = products.filter(p => { const d=daysLeft(p.expiryDate); return d!==null && d<=7 && d>=0; });
  const expiredProds  = products.filter(p => { const d=daysLeft(p.expiryDate); return d!==null && d<0; });
  const invValue = products.reduce((s,p)=>s+p.price*p.currentStock,0);
  const shopTotal = shopList.reduce((s,i)=>s+i.price*i.quantity,0);
  const checkedTotal = shopList.filter(i=>checked.has(i.productId)).reduce((s,i)=>s+i.price*i.quantity,0);
  const budgetUsed = (spent / budget) * 100;

  const filteredProds = products
    .filter(p => {
      const ms = !search || p.name.toLowerCase().includes(search.toLowerCase()) || p.category.toLowerCase().includes(search.toLowerCase());
      const mc = catFilter==="All" || p.category===catFilter;
      return ms && mc;
    })
    .sort((a,b) => {
      if (sortBy==="status") { const o={out:0,low:1,good:2}; return o[stockStatus(a)]-o[stockStatus(b)]; }
      if (sortBy==="name") return a.name.localeCompare(b.name);
      if (sortBy==="price") return b.price-a.price;
      if (sortBy==="category") return a.category.localeCompare(b.category);
      return 0;
    });

  const alerts = [
    ...products.filter(p=>stockStatus(p)==="out").map(p=>({type:"out",p,msg:`${p.name} is out of stock`})),
    ...products.filter(p=>stockStatus(p)==="low").map(p=>({type:"low",p,msg:`${p.name} low — ${p.currentStock} ${p.unit} left`})),
    ...expiringProds.map(p=>({type:"expiry",p,msg:`${p.name} expires in ${daysLeft(p.expiryDate)}d`})),
    ...expiredProds.map(p=>({type:"expired",p,msg:`${p.name} expired ${Math.abs(daysLeft(p.expiryDate))}d ago`})),
  ];

  // ─── PAGE: DASHBOARD ─────────────────────────────────────────────────────────
  const DashboardPage = () => (
    <div style={styles.page}>
      <div style={{ ...styles.pageHeader, padding:"24px 16px 56px" }}>
        <div style={{ position:"absolute", top:-30, right:-30, width:140, height:140, background:"rgba(255,255,255,0.04)", borderRadius:"50%" }} />
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start" }}>
          <div>
            <div style={{ fontFamily:"Syne,sans-serif", fontSize:11, fontWeight:700, letterSpacing:2.5, color:"#95d5b2", textTransform:"uppercase" }}>GrocerEase PH</div>
            <div style={{ fontFamily:"Syne,sans-serif", fontSize:22, fontWeight:800, color:"white", marginTop:4 }}>Dashboard 📊</div>
            <div style={{ fontSize:12, color:"#b7e4c7", marginTop:3 }}>{new Date().toLocaleDateString("en-PH",{weekday:"long",month:"long",day:"numeric"})}</div>
          </div>
          <button onClick={()=>setShowSettings(true)} style={{ background:"rgba(255,255,255,0.15)", border:"none", borderRadius:11, padding:"9px 11px", cursor:"pointer", backdropFilter:"blur(6px)" }}>
            <Settings size={17} color="white" />
          </button>
        </div>
      </div>

      <div style={{ padding:"0 14px", marginTop:-42 }}>
        {/* Stat Cards */}
        <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:11, marginBottom:13 }}>
          {[
            { label:"Total Products",   value:products.length,                  icon:<Package size={17}/>,      c:"#2d6a4f", bg:"#d8f3dc" },
            { label:"Low / Out",        value:`${lowCount} / ${outCount}`,      icon:<AlertTriangle size={17}/>, c:outCount>0?"#dc2626":"#ea580c", bg:outCount>0?"#fee2e2":"#ffedd5" },
            { label:"Expiring / Expired",value:`${expiringProds.length} / ${expiredProds.length}`, icon:<Calendar size={17}/>, c:"#d97706", bg:"#fef3c7" },
            { label:"Inventory Value",  value:`${CUR}${invValue>=1000?(invValue/1000).toFixed(1)+"k":fmt(invValue)}`, icon:<DollarSign size={17}/>, c:"#0369a1", bg:"#e0f2fe" },
          ].map((s,i)=>(
            <div key={i} style={{ ...styles.card, background:"white", borderRadius:16 }}>
              <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:8 }}>
                <div style={{ fontSize:11, color:"#6b7c73", fontWeight:500 }}>{s.label}</div>
                <div style={{ background:s.bg, color:s.c, borderRadius:9, padding:"5px 7px", display:"flex" }}>{s.icon}</div>
              </div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:22, fontWeight:800, color:"#1b2d23" }}>{s.value}</div>
            </div>
          ))}
        </div>

        {/* Budget Card */}
        <div style={{ background:"linear-gradient(135deg,#1b4332,#2d6a4f)", borderRadius:18, padding:"18px 16px", marginBottom:13, overflow:"hidden", position:"relative" }}>
          <div style={{ position:"absolute", top:-20, right:-20, width:100, height:100, background:"rgba(255,255,255,0.05)", borderRadius:"50%" }} />
          <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:10 }}>
            <div>
              <div style={{ fontSize:11, color:"#95d5b2", fontWeight:700, letterSpacing:1.5, textTransform:"uppercase" }}>Monthly Budget</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:26, fontWeight:800, color:"white", marginTop:3 }}>{CUR}{fmt(budget)}</div>
            </div>
            <div style={{ textAlign:"right" }}>
              <div style={{ fontSize:11, color:"#95d5b2" }}>Spent this month</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:700, color:spent>budget?"#fca5a5":"#6ee7b7" }}>{CUR}{fmt(spent)}</div>
            </div>
          </div>
          <div style={{ background:"rgba(255,255,255,0.15)", borderRadius:100, height:7, overflow:"hidden", marginBottom:7 }}>
            <div style={{ height:"100%", borderRadius:100, width:`${Math.min(100,budgetUsed).toFixed(1)}%`, background:spent>budget?"#fca5a5":"#6ee7b7", transition:"width 0.6s ease" }} />
          </div>
          <div style={{ display:"flex", justifyContent:"space-between" }}>
            <div style={{ fontSize:11, color:"#b7e4c7" }}>
              {spent>budget ? `⚠️ Over by ${CUR}${fmt(spent-budget)}` : `${CUR}${fmt(budget-spent)} remaining`}
            </div>
            <div style={{ fontSize:11, color:"#b7e4c7" }}>Shopping list: {CUR}{fmt(shopTotal)}</div>
          </div>
        </div>

        {/* Quick Actions */}
        <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr", gap:10, marginBottom:16 }}>
          <button onClick={generateList} style={{ ...styles.btnOrange, borderRadius:14, padding:"13px", justifyContent:"center", gap:7, fontSize:13 }}>
            <Zap size={16} /> Auto Shopping List
          </button>
          <button onClick={()=>openAdd()} style={{ ...styles.btnPrimary, borderRadius:14, padding:"13px", justifyContent:"center", gap:7, fontSize:13 }}>
            <Plus size={16} /> Add Product
          </button>
        </div>

        {/* Alerts */}
        {alerts.length > 0 && (
          <div style={{ marginBottom:16 }}>
            <div style={{ fontFamily:"Syne,sans-serif", fontSize:15, fontWeight:700, color:"#1b2d23", marginBottom:10 }}>
              Alerts <span style={{ background:"#ef4444", color:"white", borderRadius:20, padding:"1px 8px", fontSize:12 }}>{alerts.length}</span>
            </div>
            <div style={{ display:"flex", flexDirection:"column", gap:8 }}>
              {alerts.slice(0,6).map((a,i)=>{
                const bg = a.type==="out"||a.type==="expired" ? "rgba(220,38,38,0.07)" : a.type==="low" ? "rgba(234,88,12,0.07)" : "rgba(217,119,6,0.07)";
                const bc = a.type==="out"||a.type==="expired" ? "#fecaca" : a.type==="low" ? "#fed7aa" : "#fde68a";
                return (
                  <div key={i} style={{ background:bg, border:`1px solid ${bc}`, borderRadius:13, padding:"11px 13px", display:"flex", alignItems:"center", justifyContent:"space-between", gap:8 }}>
                    <div style={{ display:"flex", alignItems:"center", gap:9, flex:1 }}>
                      <span style={{ fontSize:20 }}>{EMOJI[a.p.category]||"📦"}</span>
                      <div>
                        <div style={{ fontSize:13, fontWeight:600, color:"#1b2d23" }}>{a.msg}</div>
                        <div style={{ fontSize:11, color:"#9ca3af" }}>{a.p.category} · {CUR}{a.p.price}/{a.p.unit}</div>
                      </div>
                    </div>
                    {(a.type==="out"||a.type==="low") && (
                      <button onClick={()=>addToList(a.p)} style={{ background:"#2d6a4f", border:"none", borderRadius:8, padding:"6px 10px", cursor:"pointer", color:"white", fontSize:11, fontWeight:700, fontFamily:"inherit", whiteSpace:"nowrap" }}>
                        + List
                      </button>
                    )}
                  </div>
                );
              })}
            </div>
          </div>
        )}

        {/* Recent products */}
        <div>
          <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:10 }}>
            <div style={{ fontFamily:"Syne,sans-serif", fontSize:15, fontWeight:700, color:"#1b2d23" }}>Recent Updates</div>
            <button onClick={()=>setPage("inventory")} style={{ background:"none", border:"none", color:"#2d6a4f", fontWeight:700, fontSize:13, cursor:"pointer", fontFamily:"inherit" }}>View All →</button>
          </div>
          <div style={{ display:"flex", flexDirection:"column", gap:8 }}>
            {[...products].sort((a,b)=>new Date(b.lastUpdated)-new Date(a.lastUpdated)).slice(0,5).map(p=>{
              const sc=STATUS_CFG[stockStatus(p)];
              return (
                <div key={p.id} style={{ ...styles.card, display:"flex", alignItems:"center", justifyContent:"space-between", padding:"11px 13px" }}>
                  <div style={{ display:"flex", alignItems:"center", gap:10 }}>
                    <span style={{ fontSize:24 }}>{EMOJI[p.category]||"📦"}</span>
                    <div>
                      <div style={{ fontWeight:600, fontSize:14, color:"#1b2d23" }}>{p.name}</div>
                      <div style={{ fontSize:11, color:"#9ca3af" }}>{p.currentStock} {p.unit} · {CUR}{p.price}/{p.unit}</div>
                    </div>
                  </div>
                  <div style={{ background:sc.bg, color:sc.color, borderRadius:20, padding:"3px 9px", fontSize:11, fontWeight:700, border:`1px solid ${sc.border}` }}>
                    {sc.label}
                  </div>
                </div>
              );
            })}
          </div>
        </div>
      </div>
    </div>
  );

  // ─── PAGE: INVENTORY ─────────────────────────────────────────────────────────
  const InventoryPage = () => (
    <div style={styles.page}>
      <div style={styles.pageHeader}>
        <div style={styles.pageTitle}>Inventory</div>
        <div style={{ position:"relative", marginTop:12 }}>
          <Search size={15} style={{ position:"absolute", left:11, top:"50%", transform:"translateY(-50%)", color:"#9ca3af" }} />
          <input value={search} onChange={e=>setSearch(e.target.value)} placeholder="Search products or categories…"
            style={{ ...styles.input, paddingLeft:34, background:"rgba(255,255,255,0.96)" }} />
        </div>
        <div style={{ display:"flex", gap:7, overflowX:"auto", marginTop:10, paddingBottom:2 }}>
          {["All",...CATS].map(c=>(
            <button key={c} onClick={()=>setCatFilter(c)}
              style={{ background:catFilter===c?"#f4a261":"rgba(255,255,255,0.15)", border:"none", borderRadius:20, padding:"5px 12px", color:"white", fontWeight:catFilter===c?700:500, fontSize:11, cursor:"pointer", whiteSpace:"nowrap", fontFamily:"Plus Jakarta Sans,sans-serif" }}>
              {c==="All" ? "All" : `${EMOJI[c]||""} ${c.split(" ")[0]}`}
            </button>
          ))}
        </div>
      </div>

      <div style={{ padding:"12px 14px" }}>
        <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:11 }}>
          <div style={{ fontSize:12, color:"#9ca3af" }}>{filteredProds.length} of {products.length} products</div>
          <div style={{ display:"flex", gap:5 }}>
            {[["status","Status"],["name","A-Z"],["price","Price"]].map(([v,l])=>(
              <button key={v} onClick={()=>setSortBy(v)}
                style={{ background:sortBy===v?"#2d6a4f":"#f3f4f6", border:"none", borderRadius:8, padding:"4px 9px", fontSize:11, fontWeight:600, color:sortBy===v?"white":"#6b7c73", cursor:"pointer", fontFamily:"inherit" }}>
                {l}
              </button>
            ))}
          </div>
        </div>

        <div style={{ display:"flex", flexDirection:"column", gap:10 }}>
          {filteredProds.map(p => {
            const sc = STATUS_CFG[stockStatus(p)];
            const pct = p.minStock>0 ? Math.min(100,(p.currentStock/p.minStock)*100) : 100;
            const dl = daysLeft(p.expiryDate);
            return (
              <div key={p.id} style={{ ...styles.card, border:`1px solid ${stockStatus(p)==="out"?"#fecaca":stockStatus(p)==="low"?"#fed7aa":"rgba(0,0,0,0.05)"}` }}>
                <div style={{ display:"flex", justifyContent:"space-between", alignItems:"flex-start", marginBottom:10 }}>
                  <div style={{ display:"flex", alignItems:"center", gap:10, flex:1 }}>
                    <span style={{ fontSize:28, lineHeight:1 }}>{EMOJI[p.category]||"📦"}</span>
                    <div style={{ flex:1 }}>
                      <div style={{ fontWeight:700, fontSize:14, color:"#1b2d23" }}>{p.name}</div>
                      <div style={{ fontSize:11, color:"#9ca3af" }}>{p.category} · {CUR}{p.price}/{p.unit}</div>
                      {dl!==null && (
                        <div style={{ fontSize:11, fontWeight:700, marginTop:2, color:dl<0?"#dc2626":dl<=3?"#ea580c":"#d97706" }}>
                          {dl<0?`⚠️ Expired ${Math.abs(dl)}d ago`:dl===0?"⚠️ Expires today!":dl<=3?`⚠️ Expires in ${dl}d`:`📅 ${fmtDate(p.expiryDate)}`}
                        </div>
                      )}
                      {p.notes && <div style={{ fontSize:11, color:"#9ca3af", marginTop:1, fontStyle:"italic" }}>{p.notes}</div>}
                    </div>
                  </div>
                  <div style={{ display:"flex", gap:5" }}>
                    <button onClick={()=>openEdit(p)} style={{ background:"#f0fdf4", border:"none", borderRadius:8, padding:7, cursor:"pointer" }}><Edit3 size={14} color="#2d6a4f"/></button>
                    <button onClick={()=>setDeleteId(p.id)} style={{ background:"#fef2f2", border:"none", borderRadius:8, padding:7, cursor:"pointer" }}><Trash2 size={14} color="#dc2626"/></button>
                  </div>
                </div>
                {/* Stock bar */}
                <div style={{ marginBottom:10 }}>
                  <div style={{ display:"flex", justifyContent:"space-between", fontSize:11, marginBottom:4 }}>
                    <span style={{ color:"#6b7c73" }}>Stock: <strong style={{ color:"#1b2d23" }}>{p.currentStock} {p.unit}</strong></span>
                    <span style={{ color:"#9ca3af" }}>Min: {p.minStock} {p.unit}</span>
                  </div>
                  <div style={{ background:"#f3f4f6", borderRadius:100, height:6, overflow:"hidden" }}>
                    <div style={{ height:"100%", borderRadius:100, width:`${pct.toFixed(1)}%`, background:stockStatus(p)==="out"?"#ef4444":stockStatus(p)==="low"?"#f97316":"#22c55e", transition:"width 0.4s" }} />
                  </div>
                </div>
                {/* Controls */}
                <div style={{ display:"flex", alignItems:"center", justifyContent:"space-between" }}>
                  <div style={{ display:"flex", alignItems:"center", gap:7 }}>
                    <button onClick={()=>updateStock(p.id,-1)} style={{ background:"#f3f4f6", border:"none", borderRadius:8, padding:"5px 11px", cursor:"pointer", fontWeight:700, fontSize:15, color:"#374151", fontFamily:"inherit" }}>−</button>
                    <span style={{ fontWeight:700, fontSize:15, color:"#1b2d23", minWidth:26, textAlign:"center" }}>{p.currentStock}</span>
                    <button onClick={()=>updateStock(p.id,1)} style={{ background:"#2d6a4f", border:"none", borderRadius:8, padding:"5px 11px", cursor:"pointer", fontWeight:700, fontSize:15, color:"white", fontFamily:"inherit" }}>+</button>
                  </div>
                  <div style={{ display:"flex", gap:7, alignItems:"center" }}>
                    <div style={{ background:sc.bg, color:sc.color, borderRadius:20, padding:"3px 9px", fontSize:11, fontWeight:700, border:`1px solid ${sc.border}` }}>{sc.label}</div>
                    {stockStatus(p)!=="good" && (
                      <button onClick={()=>addToList(p)} style={{ ...styles.btnOrange, borderRadius:9, padding:"5px 10px", fontSize:11, gap:4 }}>
                        <ShoppingCart size={12}/> List
                      </button>
                    )}
                  </div>
                </div>
              </div>
            );
          })}
          {filteredProds.length===0 && (
            <div style={{ textAlign:"center", padding:"50px 0", color:"#9ca3af" }}>
              <Package size={40} style={{ margin:"0 auto 10px", opacity:0.25, display:"block" }}/>
              <div style={{ fontWeight:600 }}>No products found</div>
              <div style={{ fontSize:12, marginTop:4 }}>Try a different search or filter</div>
            </div>
          )}
        </div>
      </div>

      <button onClick={()=>openAdd()} style={{ ...styles.btnOrange, position:"fixed", bottom:86, right:18, width:54, height:54, borderRadius:27, justifyContent:"center", boxShadow:"0 4px 18px rgba(244,162,97,0.55)", zIndex:100 }}>
        <Plus size={22}/>
      </button>
    </div>
  );

  // ─── PAGE: SHOPPING LIST ──────────────────────────────────────────────────────
  const ShoppingListPage = () => {
    const [newItem, setNewItem] = useState({ name:"", price:0, qty:1, unit:"pcs" });
    const [showAdd, setShowAdd] = useState(false);

    const addManual = () => {
      if (!newItem.name.trim()) return;
      setShopList(s=>[...s,{productId:"manual-"+uid(),name:newItem.name,category:"Other",unit:newItem.unit,price:newItem.price,quantity:newItem.qty}]);
      setNewItem({name:"",price:0,qty:1,unit:"pcs"});
      setShowAdd(false);
      showToast("Item added");
    };

    const unchecked = shopList.filter(i=>!checked.has(i.productId));
    const checkedItems = shopList.filter(i=>checked.has(i.productId));
    const byCategory = CATS.reduce((acc,cat)=>{
      const items=unchecked.filter(i=>i.category===cat);
      if(items.length) acc[cat]=items;
      return acc;
    },{});

    return (
      <div style={styles.page}>
        <div style={styles.pageHeader}>
          <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center" }}>
            <div style={styles.pageTitle}>Shopping List</div>
            <div style={{ display:"flex", gap:7 }}>
              <button onClick={()=>setShowAdd(!showAdd)} style={{ background:"rgba(255,255,255,0.2)", border:"none", borderRadius:9, padding:"7px 11px", cursor:"pointer", color:"white", display:"flex", alignItems:"center", gap:5, fontSize:12, fontWeight:600, fontFamily:"inherit" }}>
                <Plus size={13}/> Manual
              </button>
              <button onClick={generateList} style={{ background:"rgba(255,255,255,0.2)", border:"none", borderRadius:9, padding:"7px 11px", cursor:"pointer", color:"white", display:"flex", alignItems:"center", gap:5, fontSize:12, fontWeight:600, fontFamily:"inherit" }}>
                <RefreshCw size={13}/> Auto
              </button>
            </div>
          </div>
          {/* Budget summary bar */}
          <div style={{ background:"rgba(255,255,255,0.12)", borderRadius:13, padding:"11px 13px", marginTop:12, display:"flex", justifyContent:"space-between" }}>
            <div>
              <div style={{ fontSize:10, color:"#95d5b2", textTransform:"uppercase", letterSpacing:1.2 }}>Total Est.</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:800, color:"white" }}>{CUR}{fmt(shopTotal)}</div>
            </div>
            <div style={{ textAlign:"center" }}>
              <div style={{ fontSize:10, color:"#95d5b2", textTransform:"uppercase", letterSpacing:1.2 }}>In Cart</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:800, color:"#6ee7b7" }}>{CUR}{fmt(checkedTotal)}</div>
            </div>
            <div style={{ textAlign:"right" }}>
              <div style={{ fontSize:10, color:"#95d5b2", textTransform:"uppercase", letterSpacing:1.2 }}>Budget</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:800, color:shopTotal>budget?"#fca5a5":"white" }}>{CUR}{fmt(budget)}</div>
            </div>
          </div>
          {shopTotal>budget && (
            <div style={{ background:"rgba(220,38,38,0.25)", border:"1px solid rgba(220,38,38,0.4)", borderRadius:9, padding:"7px 12px", marginTop:8, fontSize:12, fontWeight:600, color:"#fecaca" }}>
              ⚠️ Over budget by {CUR}{fmt(shopTotal-budget)} — consider reducing quantities
            </div>
          )}
        </div>

        <div style={{ padding:"14px 14px 100px" }}>
          {/* Manual add row */}
          {showAdd && (
            <div style={{ ...styles.card, marginBottom:12 }}>
              <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:10 }}>Add Custom Item</div>
              <div style={{ display:"flex", flexDirection:"column", gap:8 }}>
                <input value={newItem.name} onChange={e=>setNewItem(n=>({...n,name:e.target.value}))} placeholder="Item name" style={styles.input}/>
                <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr 1fr", gap:7 }}>
                  <input value={newItem.price} onChange={e=>setNewItem(n=>({...n,price:parseFloat(e.target.value)||0}))} type="number" min="0" placeholder="Price" style={styles.input}/>
                  <input value={newItem.qty} onChange={e=>setNewItem(n=>({...n,qty:parseFloat(e.target.value)||1}))} type="number" min="1" placeholder="Qty" style={styles.input}/>
                  <select value={newItem.unit} onChange={e=>setNewItem(n=>({...n,unit:e.target.value}))} style={styles.select}>
                    {UNITS.map(u=><option key={u}>{u}</option>)}
                  </select>
                </div>
                <div style={{ display:"flex", gap:8 }}>
                  <button onClick={addManual} style={{ ...styles.btnPrimary, flex:1, justifyContent:"center" }}>Add Item</button>
                  <button onClick={()=>setShowAdd(false)} style={{ ...styles.btnSecondary }}>Cancel</button>
                </div>
              </div>
            </div>
          )}

          {shopList.length===0 ? (
            <div style={{ textAlign:"center", padding:"60px 0" }}>
              <ShoppingCart size={44} style={{ margin:"0 auto 12px", opacity:0.2, display:"block" }}/>
              <div style={{ fontWeight:600, color:"#6b7c73", fontSize:15 }}>Your list is empty</div>
              <div style={{ fontSize:12, color:"#9ca3af", marginTop:4, marginBottom:18 }}>Auto-generate from low stock or add items manually</div>
              <button onClick={generateList} style={{ ...styles.btnPrimary, display:"inline-flex", justifyContent:"center", gap:7 }}>
                <Zap size={15}/> Generate from Inventory
              </button>
            </div>
          ) : (
            <>
              {/* Grouped unchecked */}
              {Object.entries(byCategory).map(([cat, items])=>(
                <div key={cat} style={{ marginBottom:14 }}>
                  <div style={{ fontSize:12, fontWeight:700, color:"#6b7c73", textTransform:"uppercase", letterSpacing:1, marginBottom:8, display:"flex", alignItems:"center", gap:5 }}>
                    <span>{EMOJI[cat]||"📦"}</span> {cat}
                  </div>
                  <div style={{ display:"flex", flexDirection:"column", gap:8 }}>
                    {items.map(item=>(
                      <div key={item.productId} style={{ ...styles.card, display:"flex", alignItems:"center", gap:10 }}>
                        <button onClick={()=>toggleCheck(item.productId)} style={{ width:22, height:22, border:"2px solid #d1d5db", borderRadius:7, background:"none", cursor:"pointer", flexShrink:0 }}/>
                        <div style={{ flex:1 }}>
                          <div style={{ fontWeight:600, fontSize:14, color:"#1b2d23" }}>{item.name}</div>
                          <div style={{ fontSize:11, color:"#9ca3af" }}>{CUR}{item.price}/{item.unit}</div>
                        </div>
                        <div style={{ textAlign:"right" }}>
                          <div style={{ fontWeight:700, color:"#1b2d23", fontSize:14 }}>{CUR}{fmt(item.price*item.quantity)}</div>
                          <div style={{ display:"flex", gap:4, marginTop:4, justifyContent:"flex-end", alignItems:"center" }}>
                            <button onClick={()=>setShopList(s=>s.map(i=>i.productId===item.productId?{...i,quantity:Math.max(1,i.quantity-1)}:i))}
                              style={{ background:"#f3f4f6", border:"none", borderRadius:6, padding:"2px 8px", cursor:"pointer", fontWeight:700, color:"#374151", fontFamily:"inherit" }}>−</button>
                            <span style={{ fontSize:13, fontWeight:600, minWidth:16, textAlign:"center" }}>{item.quantity}</span>
                            <button onClick={()=>setShopList(s=>s.map(i=>i.productId===item.productId?{...i,quantity:i.quantity+1}:i))}
                              style={{ background:"#2d6a4f", border:"none", borderRadius:6, padding:"2px 8px", cursor:"pointer", fontWeight:700, color:"white", fontFamily:"inherit" }}>+</button>
                          </div>
                        </div>
                        <button onClick={()=>removeFromList(item.productId)} style={{ background:"none", border:"none", cursor:"pointer", color:"#d1d5db", padding:3, flexShrink:0 }}><X size={15}/></button>
                      </div>
                    ))}
                  </div>
                </div>
              ))}
              {/* unchecked "Other" / custom */}
              {unchecked.filter(i=>i.category==="Other"||!CATS.includes(i.category)).length > 0 && !byCategory["Other"] && (
                <div style={{ display:"flex", flexDirection:"column", gap:8, marginBottom:14 }}>
                  {unchecked.filter(i=>!CATS.includes(i.category)).map(item=>(
                    <div key={item.productId} style={{ ...styles.card, display:"flex", alignItems:"center", gap:10 }}>
                      <button onClick={()=>toggleCheck(item.productId)} style={{ width:22, height:22, border:"2px solid #d1d5db", borderRadius:7, background:"none", cursor:"pointer", flexShrink:0 }}/>
                      <div style={{ flex:1 }}>
                        <div style={{ fontWeight:600, fontSize:14, color:"#1b2d23" }}>{item.name}</div>
                        <div style={{ fontSize:11, color:"#9ca3af" }}>{item.quantity} {item.unit} · {CUR}{item.price}</div>
                      </div>
                      <div style={{ fontWeight:700, color:"#1b2d23" }}>{CUR}{fmt(item.price*item.quantity)}</div>
                      <button onClick={()=>removeFromList(item.productId)} style={{ background:"none", border:"none", cursor:"pointer", color:"#d1d5db", padding:3 }}><X size={15}/></button>
                    </div>
                  ))}
                </div>
              )}

              {/* In Cart */}
              {checkedItems.length > 0 && (
                <div style={{ marginBottom:12 }}>
                  <div style={{ fontSize:12, fontWeight:700, color:"#16a34a", textTransform:"uppercase", letterSpacing:1, marginBottom:8 }}>
                    ✓ In Cart ({checkedItems.length})
                  </div>
                  <div style={{ display:"flex", flexDirection:"column", gap:7 }}>
                    {checkedItems.map(item=>(
                      <div key={item.productId} style={{ background:"rgba(22,163,74,0.06)", border:"1px solid #bbf7d0", borderRadius:13, padding:"10px 13px", display:"flex", alignItems:"center", gap:10 }}>
                        <button onClick={()=>toggleCheck(item.productId)} style={{ width:22, height:22, background:"#22c55e", border:"none", borderRadius:7, cursor:"pointer", display:"flex", alignItems:"center", justifyContent:"center", flexShrink:0 }}>
                          <Check size={13} color="white"/>
                        </button>
                        <div style={{ flex:1, textDecoration:"line-through", color:"#9ca3af", fontSize:13 }}>{item.name} × {item.quantity}</div>
                        <div style={{ fontWeight:700, color:"#16a34a", fontSize:13 }}>{CUR}{fmt(item.price*item.quantity)}</div>
                      </div>
                    ))}
                  </div>
                </div>
              )}

              {checkedItems.length > 0 && (
                <button onClick={markBought} style={{ ...styles.btnPrimary, width:"100%", justifyContent:"center", padding:"15px", fontSize:14, marginBottom:9, borderRadius:14 }}>
                  ✓ Update Stock & Remove Checked · {CUR}{fmt(checkedTotal)}
                </button>
              )}
              <button onClick={()=>{setShopList([]);setChecked(new Set());}} style={{ width:"100%", background:"none", border:"1px solid #e5e7eb", borderRadius:14, padding:"12px", color:"#9ca3af", fontWeight:600, fontSize:13, cursor:"pointer", fontFamily:"inherit" }}>
                Clear All
              </button>
            </>
          )}
        </div>
      </div>
    );
  };

  // ─── PAGE: REPORTS ────────────────────────────────────────────────────────────
  const ReportsPage = () => {
    const invVal = products.reduce((s,p)=>s+p.price*p.currentStock,0);
    const stockData = CATS.map(cat=>({
      name: cat.split(" ")[0],
      good: products.filter(p=>p.category===cat&&stockStatus(p)==="good").length,
      low:  products.filter(p=>p.category===cat&&stockStatus(p)==="low").length,
      out:  products.filter(p=>p.category===cat&&stockStatus(p)==="out").length,
    })).filter(d=>d.good+d.low+d.out>0);

    const pieData = CATS.map((cat,i)=>({
      name: cat,
      value: Math.round(products.filter(p=>p.category===cat).reduce((s,p)=>s+p.price*p.currentStock,0)),
      color: PIE_COLORS[i%PIE_COLORS.length],
    })).filter(d=>d.value>0);

    return (
      <div style={styles.page}>
        <div style={styles.pageHeader}>
          <div style={styles.pageTitle}>Reports & Analytics</div>
          <div style={{ fontSize:12, color:"#95d5b2", marginTop:3 }}>Inventory insights at a glance</div>
        </div>
        <div style={{ padding:"14px 14px 100px" }}>
          {/* Summary row */}
          <div style={{ display:"grid", gridTemplateColumns:"1fr 1fr 1fr", gap:9, marginBottom:14 }}>
            {[
              {label:"Products", value:products.length, c:"#2d6a4f"},
              {label:"Low/Out",  value:lowCount+outCount, c:outCount>0?"#dc2626":"#ea580c"},
              {label:"Inv. Value",value:`${CUR}${invVal>=1000?(invVal/1000).toFixed(1)+"k":fmt(invVal)}`, c:"#0369a1"},
            ].map((s,i)=>(
              <div key={i} style={{ ...styles.card, textAlign:"center" }}>
                <div style={{ fontFamily:"Syne,sans-serif", fontSize:20, fontWeight:800, color:s.c }}>{s.value}</div>
                <div style={{ fontSize:10, color:"#9ca3af", marginTop:3 }}>{s.label}</div>
              </div>
            ))}
          </div>

          {/* Budget progress */}
          <div style={{ ...styles.card, marginBottom:13 }}>
            <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:12 }}>Budget Tracker</div>
            <div style={{ display:"flex", justifyContent:"space-between", fontSize:12, marginBottom:6 }}>
              <span style={{ color:"#6b7c73" }}>Spent: <strong style={{ color:"#1b2d23" }}>{CUR}{fmt(spent)}</strong></span>
              <span style={{ color:"#6b7c73" }}>Budget: <strong style={{ color:"#1b2d23" }}>{CUR}{fmt(budget)}</strong></span>
            </div>
            <div style={{ background:"#f3f4f6", borderRadius:100, height:10, overflow:"hidden", marginBottom:6 }}>
              <div style={{ height:"100%", borderRadius:100, width:`${Math.min(100,budgetUsed).toFixed(1)}%`, background:spent>budget?"#ef4444":budgetUsed>75?"#f97316":"#22c55e" }}/>
            </div>
            <div style={{ fontSize:11, color:"#9ca3af" }}>{Math.min(100,budgetUsed).toFixed(1)}% used · {CUR}{fmt(Math.max(0,budget-spent))} remaining</div>
          </div>

          {/* Stock chart */}
          <div style={{ ...styles.card, marginBottom:13 }}>
            <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:14 }}>Stock Status by Category</div>
            <ResponsiveContainer width="100%" height={200}>
              <BarChart data={stockData} margin={{top:0,right:0,left:-24,bottom:0}}>
                <CartesianGrid strokeDasharray="3 3" stroke="#f0f0f0"/>
                <XAxis dataKey="name" tick={{fontSize:10, fill:"#9ca3af"}}/>
                <YAxis tick={{fontSize:10, fill:"#9ca3af"}} allowDecimals={false}/>
                <Tooltip contentStyle={{borderRadius:12,border:"1px solid #e5e7eb",fontSize:12}}/>
                <Bar dataKey="good" fill="#22c55e" radius={[4,4,0,0]} name="In Stock"/>
                <Bar dataKey="low"  fill="#f97316" radius={[4,4,0,0]} name="Low"/>
                <Bar dataKey="out"  fill="#ef4444" radius={[4,4,0,0]} name="Out"/>
              </BarChart>
            </ResponsiveContainer>
          </div>

          {/* Value pie */}
          {pieData.length>0 && (
            <div style={{ ...styles.card, marginBottom:13 }}>
              <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:14 }}>Inventory Value by Category</div>
              <ResponsiveContainer width="100%" height={220}>
                <PieChart>
                  <Pie data={pieData} dataKey="value" nameKey="name" cx="50%" cy="50%" outerRadius={85} paddingAngle={2}>
                    {pieData.map((d,i)=><Cell key={i} fill={d.color}/>)}
                  </Pie>
                  <Tooltip formatter={v=>`${CUR}${fmt(v)}`} contentStyle={{borderRadius:12,border:"1px solid #e5e7eb",fontSize:12}}/>
                  <Legend iconType="circle" iconSize={9} wrapperStyle={{fontSize:11}}/>
                </PieChart>
              </ResponsiveContainer>
            </div>
          )}

          {/* Products table */}
          <div style={styles.card}>
            <div style={{ fontSize:13, fontWeight:700, color:"#1b2d23", marginBottom:12 }}>Full Inventory Summary</div>
            <div style={{ overflowX:"auto" }}>
              <table style={{ width:"100%", borderCollapse:"collapse", fontSize:12 }}>
                <thead>
                  <tr style={{ borderBottom:"2px solid #f3f4f6" }}>
                    {["Product","Cat","Stock","Price/u","Value","Status"].map(h=>(
                      <th key={h} style={{ padding:"7px 5px", textAlign:"left", color:"#9ca3af", fontWeight:600, whiteSpace:"nowrap" }}>{h}</th>
                    ))}
                  </tr>
                </thead>
                <tbody>
                  {[...products].sort((a,b)=>{const o={out:0,low:1,good:2};return o[stockStatus(a)]-o[stockStatus(b)];}).map(p=>{
                    const sc=STATUS_CFG[stockStatus(p)];
                    return (
                      <tr key={p.id} style={{ borderBottom:"1px solid #fafafa" }}>
                        <td style={{ padding:"7px 5px", fontWeight:500, color:"#1b2d23", maxWidth:100, overflow:"hidden", textOverflow:"ellipsis", whiteSpace:"nowrap" }}>{p.name}</td>
                        <td style={{ padding:"7px 5px" }}>{EMOJI[p.category]||"📦"}</td>
                        <td style={{ padding:"7px 5px", color:"#6b7c73" }}>{p.currentStock}{p.unit}</td>
                        <td style={{ padding:"7px 5px" }}>{CUR}{p.price}</td>
                        <td style={{ padding:"7px 5px", fontWeight:600, color:"#1b2d23" }}>{CUR}{fmt(p.price*p.currentStock)}</td>
                        <td style={{ padding:"7px 5px" }}>
                          <span style={{ background:sc.bg, color:sc.color, borderRadius:6, padding:"2px 6px", fontSize:10, fontWeight:700, whiteSpace:"nowrap" }}>
                            {sc.label==="In Stock"?"✓ OK":sc.label==="Low Stock"?"⚠ Low":"✕ Out"}
                          </span>
                        </td>
                      </tr>
                    );
                  })}
                </tbody>
                <tfoot>
                  <tr style={{ borderTop:"2px solid #f3f4f6", background:"#fafafa" }}>
                    <td colSpan={4} style={{ padding:"9px 5px", fontWeight:700, color:"#1b2d23" }}>Total</td>
                    <td colSpan={2} style={{ padding:"9px 5px", fontWeight:800, color:"#2d6a4f", fontSize:14, fontFamily:"Syne,sans-serif" }}>{CUR}{fmt(invVal)}</td>
                  </tr>
                </tfoot>
              </table>
            </div>
          </div>
        </div>
      </div>
    );
  };

  // ─── NAV ─────────────────────────────────────────────────────────────────────
  const navItems = [
    { id:"dashboard", icon:<LayoutDashboard size={21}/>, label:"Home" },
    { id:"inventory",  icon:<Package size={21}/>,        label:"Stock", badge: outCount > 0 ? outCount : null },
    { id:"shopping",   icon:<ShoppingCart size={21}/>,   label:"List",  badge: shopList.length||null },
    { id:"scanner",    icon:<QrCode size={21}/>,         label:"Scan" },
    { id:"reports",    icon:<BarChart2 size={21}/>,      label:"Reports" },
  ];

  // ─── RENDER ───────────────────────────────────────────────────────────────────
  return (
    <>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=Syne:wght@700;800&family=Plus+Jakarta+Sans:wght@400;500;600;700&display=swap');
        *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
        body { font-family:'Plus Jakarta Sans',sans-serif; background:#f0f9f4; color:#1b2d23; -webkit-tap-highlight-color:transparent; }
        ::-webkit-scrollbar { display:none; }
        input, select, textarea, button { font-family:'Plus Jakarta Sans',sans-serif; }
        input:focus, select:focus, textarea:focus { border-color:#52b788 !important; outline:none; box-shadow:0 0 0 3px rgba(82,183,136,0.15); }
      `}</style>

      <div style={{ maxWidth:480, margin:"0 auto", minHeight:"100vh", background:"#f0f9f4", position:"relative" }}>

        {/* Page Content */}
        {page==="dashboard" && <DashboardPage/>}
        {page==="inventory" && <InventoryPage/>}
        {page==="shopping"  && <ShoppingListPage/>}
        {page==="scanner"   && <ScannerPage products={products} onUpdateStock={updateStock} onEdit={openEdit} onNewProduct={openAdd} onToast={showToast}/>}
        {page==="reports"   && <ReportsPage/>}

        {/* Bottom Navigation */}
        <nav style={{ position:"fixed", bottom:0, left:"50%", transform:"translateX(-50%)", width:"100%", maxWidth:480, background:"white", borderTop:"0.5px solid #e5e7eb", display:"flex", zIndex:200, paddingBottom:"env(safe-area-inset-bottom)", boxShadow:"0 -2px 20px rgba(0,0,0,0.07)" }}>
          {navItems.map(item=>(
            <button key={item.id} onClick={()=>setPage(item.id)}
              style={{ flex:1, display:"flex", flexDirection:"column", alignItems:"center", padding:"10px 0 12px", background:"none", border:"none", cursor:"pointer", gap:3, position:"relative" }}>
              <div style={{ color:page===item.id?"#2d6a4f":"#9ca3af", transition:"color 0.2s", transform:page===item.id?"scale(1.05)":"scale(1)", transition:"all 0.2s" }}>
                {item.icon}
              </div>
              <span style={{ fontSize:10, fontWeight:page===item.id?700:500, color:page===item.id?"#2d6a4f":"#9ca3af" }}>{item.label}</span>
              {item.badge && (
                <div style={{ position:"absolute", top:7, right:"calc(50% - 18px)", background:"#ef4444", color:"white", borderRadius:10, fontSize:9, fontWeight:700, padding:"1px 5px", minWidth:16, textAlign:"center" }}>
                  {item.badge}
                </div>
              )}
              {page===item.id && (
                <div style={{ position:"absolute", top:0, left:"15%", right:"15%", height:2.5, background:"#2d6a4f", borderRadius:"0 0 3px 3px" }}/>
              )}
            </button>
          ))}
        </nav>

        {/* Modals */}
        {modal && (
          <ProductModal
            editProduct={modal==="edit" ? editProd : null}
            initialBarcode={typeof modal==="object" ? modal.barcode : ""}
            onSave={saveProduct}
            onClose={()=>{ setModal(null); setEditProd(null); }}
            onToast={showToast}
          />
        )}

        {showSettings && (
          <div style={styles.overlay} onClick={e=>e.target===e.currentTarget&&setShowSettings(false)}>
            <div style={{ ...styles.sheet, paddingBottom:48 }}>
              <div style={{ display:"flex", justifyContent:"space-between", alignItems:"center", marginBottom:18 }}>
                <div style={{ fontFamily:"Syne,sans-serif", fontSize:18, fontWeight:700, color:"#1b2d23" }}>Settings</div>
                <button onClick={()=>setShowSettings(false)} style={{ background:"#f3f4f6", border:"none", borderRadius:10, padding:8, cursor:"pointer" }}><X size={17} color="#374151"/></button>
              </div>
              <Field label={`Monthly Budget (${CUR})`}>
                <input type="number" defaultValue={budget} id="budget-input" min="0" style={{ ...styles.input, fontSize:22, fontWeight:700, fontFamily:"Syne,sans-serif" }}/>
              </Field>
              <button onClick={()=>{ setBudget(parseFloat(document.getElementById("budget-input").value)||budget); setShowSettings(false); showToast("Budget saved!"); }}
                style={{ ...styles.btnPrimary, width:"100%", justifyContent:"center", padding:"14px", fontSize:15, marginTop:14, borderRadius:14 }}>
                Save Budget
              </button>
              <button onClick={()=>{ setSpent(0); setShowSettings(false); showToast("Spending reset"); }}
                style={{ width:"100%", background:"none", border:"1px solid #e5e7eb", borderRadius:14, padding:"12px", color:"#6b7c73", fontWeight:600, fontSize:13, cursor:"pointer", fontFamily:"inherit", marginTop:9 }}>
                Reset Monthly Spending
              </button>
              <div style={{ borderTop:"1px solid #f3f4f6", marginTop:16, paddingTop:14 }}>
                <div style={{ fontSize:12, fontWeight:700, color:"#9ca3af", marginBottom:10, textTransform:"uppercase", letterSpacing:1 }}>Danger Zone</div>
                <button onClick={()=>{ setProducts(SEED); setShopList([]); setChecked(new Set()); setBudget(5000); setSpent(0); setShowSettings(false); showToast("All data reset"); }}
                  style={{ ...styles.btnDanger, width:"100%", justifyContent:"center", fontSize:13 }}>
                  Reset All Data to Demo
                </button>
              </div>
            </div>
          </div>
        )}

        {deleteId && (
          <div style={{ ...styles.overlay, alignItems:"center", justifyContent:"center" }}>
            <div style={{ background:"white", borderRadius:20, padding:"24px 20px", width:"90%", maxWidth:320, textAlign:"center" }}>
              <div style={{ fontSize:40, marginBottom:10 }}>🗑️</div>
              <div style={{ fontFamily:"Syne,sans-serif", fontSize:18, fontWeight:700, color:"#1b2d23", marginBottom:6 }}>Delete Product?</div>
              <div style={{ fontSize:13, color:"#9ca3af", marginBottom:22 }}>This will remove the product from your inventory and shopping list.</div>
              <div style={{ display:"flex", gap:9 }}>
                <button onClick={()=>setDeleteId(null)} style={{ flex:1, background:"#f3f4f6", border:"none", borderRadius:12, padding:"13px", fontWeight:600, cursor:"pointer", fontFamily:"inherit" }}>Cancel</button>
                <button onClick={()=>deleteProduct(deleteId)} style={{ flex:1, background:"#dc2626", border:"none", borderRadius:12, padding:"13px", color:"white", fontWeight:700, cursor:"pointer", fontFamily:"inherit" }}>Delete</button>
              </div>
            </div>
          </div>
        )}

        {/* Toast */}
        {toast && (
          <div style={{ position:"fixed", top:18, left:"50%", transform:"translateX(-50%)", background:toast.type==="error"?"#dc2626":"#1b4332", color:"white", borderRadius:100, padding:"10px 20px", fontSize:13, fontWeight:600, zIndex:9999, whiteSpace:"nowrap", boxShadow:"0 4px 18px rgba(0,0,0,0.25)", pointerEvents:"none", fontFamily:"Plus Jakarta Sans,sans-serif" }}>
            {toast.msg}
          </div>
        )}
      </div>
    </>
  );
}
