import React, { useState, useEffect, useRef, createContext, useContext, useMemo } from "react";
import { motion, AnimatePresence } from "framer-motion";
import {
  Utensils, Heart, Building2, Users, MapPin, Clock, Camera, Send,
  Search, Filter, Bell, CheckCircle2, Circle, Package, TrendingUp,
  ChevronRight, X, Sun, Moon, Menu, LayoutDashboard, PlusCircle,
  History, BarChart3, LogOut, Star, Truck, ListChecks, ShieldCheck,
  ArrowRight, Sparkles, Leaf
} from "lucide-react";
import {
  ResponsiveContainer, AreaChart, Area, XAxis, YAxis, Tooltip,
  BarChart, Bar, CartesianGrid, PieChart, Pie, Cell
} from "recharts";

/* =========================================================
   DESIGN TOKENS
   Display: Sora (geometric, rounded, confident)
   Body: Inter (neutral, legible)
   Utility/data: JetBrains Mono (stats, timestamps, chips)
   Signature: the animated "bridge" arc in the hero — a
   dotted route from a donor pin to a community pin with a
   pulsing food-parcel dot travelling across it.
   ========================================================= */

const THEME = {
  light: {
    bg: "#F4F8F4",
    bgAlt: "#FFFFFF",
    card: "rgba(255,255,255,0.72)",
    cardSolid: "#FFFFFF",
    border: "rgba(46,125,50,0.14)",
    text: "#122015",
    textMuted: "#5B6B5E",
    green: "#2E7D32",
    greenDark: "#1B5E20",
    greenSoft: "#E6F1E7",
    orange: "#FF9800",
    orangeSoft: "#FFF1DC",
    shadow: "0 12px 32px rgba(20,50,25,0.08)",
  },
  dark: {
    bg: "#0E1712",
    bgAlt: "#122019",
    card: "rgba(24,38,30,0.72)",
    cardSolid: "#152219",
    border: "rgba(120,200,140,0.14)",
    text: "#EAF3EB",
    textMuted: "#94A79A",
    green: "#4CAF50",
    greenDark: "#81C784",
    greenSoft: "#16261C",
    orange: "#FFB74D",
    orangeSoft: "#2A2013",
    shadow: "0 16px 40px rgba(0,0,0,0.45)",
  },
};

/* =========================================================
   DUMMY DATA
   ========================================================= */

const STATS = [
  { label: "Meals Rescued", value: 48210, suffix: "+", icon: Utensils },
  { label: "Kg Food Saved", value: 19340, suffix: "+", icon: Leaf },
  { label: "Verified NGOs", value: 312, suffix: "", icon: ShieldCheck },
  { label: "Restaurants Connected", value: 876, suffix: "", icon: Building2 },
];

const STEPS = [
  { n: "01", title: "Register", desc: "Create an account as a donor or a verified receiving organization.", icon: Users },
  { n: "02", title: "Verify Account", desc: "NGOs and homes go through a quick document verification step.", icon: ShieldCheck },
  { n: "03", title: "Donate or Request", desc: "List surplus food, or browse what's available nearby right now.", icon: Package },
  { n: "04", title: "Accept Request", desc: "Donor and recipient confirm quantity, timing, and pickup details.", icon: CheckCircle2 },
  { n: "05", title: "Pickup & Delivery", desc: "Food moves within the hour, tracked from kitchen to doorstep.", icon: Truck },
];

const DONOR_DONATIONS = [
  { id: "FB-1042", name: "Vegetable Biryani", type: "Veg", meals: 40, status: "Pending", time: "Prepared 6:30 PM · Expires 10:30 PM", ngo: "—" },
  { id: "FB-1041", name: "Chicken Curry + Rice", type: "Non-Veg", meals: 65, status: "Accepted", time: "Prepared 1:00 PM · Expires 5:00 PM", ngo: "Snehalaya Old Age Home" },
  { id: "FB-1038", name: "Bread & Sandwiches", type: "Veg", meals: 25, status: "Completed", time: "Delivered yesterday, 8:12 PM", ngo: "Little Sparrows Orphanage" },
  { id: "FB-1035", name: "Sambar & Rice", type: "Veg", meals: 50, status: "Completed", time: "Delivered 2 days ago", ngo: "Karuna Shelter Home" },
];

const NEARBY_DONATIONS = [
  { id: "FB-2091", name: "Paneer Butter Masala + Naan", type: "Veg", meals: 30, distance: "1.2 km", donor: "Hotel Green Leaf", expires: "in 2h 10m" },
  { id: "FB-2090", name: "Mutton Biryani", type: "Non-Veg", meals: 45, distance: "2.8 km", donor: "Royal Feast Caterers", expires: "in 45m" },
  { id: "FB-2088", name: "Fruit Platters", type: "Veg", meals: 20, distance: "0.6 km", donor: "Spice Route Restaurant", expires: "in 4h" },
  { id: "FB-2085", name: "Idli & Chutney", type: "Veg", meals: 60, distance: "3.4 km", donor: "Wedding Hall — Anand Function Center", expires: "in 3h 20m" },
  { id: "FB-2081", name: "Veg Pulao + Raita", type: "Veg", meals: 35, distance: "1.9 km", donor: "Cafe Coriander", expires: "in 1h 30m" },
];

const NGO_HISTORY = [
  { id: "FB-2001", name: "Curd Rice & Pickle", meals: 40, donor: "Hotel Green Leaf", status: "Completed", date: "28 Jul" },
  { id: "FB-1998", name: "Chapati & Dal", meals: 55, donor: "Spice Route Restaurant", status: "Completed", date: "26 Jul" },
  { id: "FB-1990", name: "Snack Boxes", meals: 30, donor: "Cafe Coriander", status: "Completed", date: "22 Jul" },
];

const NOTIFICATIONS = [
  { id: 1, text: "New donation available 0.6 km away — Fruit Platters (20 meals)", time: "2 min ago", type: "food" },
  { id: 2, text: "Your request for Paneer Butter Masala was accepted", time: "18 min ago", type: "accepted" },
  { id: 3, text: "Pickup for FB-2001 has been scheduled for 7:30 PM", time: "1 hr ago", type: "pickup" },
];

const ANALYTICS_WEEK = [
  { day: "Mon", meals: 40 }, { day: "Tue", meals: 65 }, { day: "Wed", meals: 30 },
  { day: "Thu", meals: 80 }, { day: "Fri", meals: 55 }, { day: "Sat", meals: 95 }, { day: "Sun", meals: 70 },
];

const DONATION_SPLIT = [
  { name: "Veg", value: 68 },
  { name: "Non-Veg", value: 32 },
];

/* =========================================================
   THEME + TOAST CONTEXT
   ========================================================= */

const AppCtx = createContext(null);
const useApp = () => useContext(AppCtx);

function useCountUp(target, duration = 1400, start) {
  const [val, setVal] = useState(0);
  useEffect(() => {
    if (!start) return;
    let raf, startTime;
    const step = (t) => {
      if (!startTime) startTime = t;
      const progress = Math.min((t - startTime) / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3);
      setVal(Math.floor(eased * target));
      if (progress < 1) raf = requestAnimationFrame(step);
    };
    raf = requestAnimationFrame(step);
    return () => cancelAnimationFrame(raf);
  }, [start, target, duration]);
  return val;
}

/* =========================================================
   SHARED BITS
   ========================================================= */

function Logo({ t }) {
  return (
    <div style={{ display: "flex", alignItems: "center", gap: 9 }}>
      <div style={{
        width: 34, height: 34, borderRadius: 10, background: `linear-gradient(135deg, ${t.green}, ${t.greenDark})`,
        display: "flex", alignItems: "center", justifyContent: "center", boxShadow: t.shadow, flexShrink: 0,
      }}>
        <Utensils size={17} color="#fff" strokeWidth={2.4} />
      </div>
      <span style={{ fontFamily: "'Sora', sans-serif", fontWeight: 700, fontSize: 19, letterSpacing: -0.4, color: t.text }}>
        Food<span style={{ color: t.green }}>Bridge</span>
      </span>
    </div>
  );
}

function StatusChip({ status, t }) {
  const map = {
    Pending: { bg: t.orangeSoft, fg: t.orange, dot: t.orange },
    Accepted: { bg: t.greenSoft, fg: t.green, dot: t.green },
    Completed: { bg: t.greenSoft, fg: t.greenDark, dot: t.greenDark },
  };
  const c = map[status] || map.Pending;
  return (
    <span style={{
      display: "inline-flex", alignItems: "center", gap: 6, padding: "4px 11px", borderRadius: 999,
      background: c.bg, color: c.fg, fontSize: 12, fontWeight: 600, fontFamily: "'JetBrains Mono', monospace",
    }}>
      <span style={{ width: 6, height: 6, borderRadius: 999, background: c.dot }} />
      {status}
    </span>
  );
}

function Toasts() {
  const { toasts, t } = useApp();
  return (
    <div style={{ position: "fixed", top: 84, right: 18, zIndex: 200, display: "flex", flexDirection: "column", gap: 10, maxWidth: 320 }}>
      <AnimatePresence>
        {toasts.map((tt) => (
          <motion.div key={tt.id}
            initial={{ opacity: 0, x: 60, scale: 0.9 }}
            animate={{ opacity: 1, x: 0, scale: 1 }}
            exit={{ opacity: 0, x: 60, scale: 0.9 }}
            style={{
              background: t.cardSolid, border: `1px solid ${t.border}`, borderRadius: 14, padding: "12px 14px",
              boxShadow: t.shadow, display: "flex", gap: 10, alignItems: "flex-start",
            }}>
            <CheckCircle2 size={18} color={t.green} style={{ flexShrink: 0, marginTop: 1 }} />
            <span style={{ fontSize: 13.5, color: t.text, lineHeight: 1.4 }}>{tt.message}</span>
          </motion.div>
        ))}
      </AnimatePresence>
    </div>
  );
}

/* =========================================================
   NAVBAR
   ========================================================= */

function Navbar() {
  const { t, dark, setDark, setView, view } = useApp();
  const [open, setOpen] = useState(false);
  const isDashboard = view === "donor" || view === "ngo";

  return (
    <div style={{
      position: "sticky", top: 0, zIndex: 100, backdropFilter: "blur(14px)",
      background: t.dark === undefined ? undefined : (dark ? "rgba(14,23,18,0.72)" : "rgba(244,248,244,0.72)"),
      borderBottom: `1px solid ${t.border}`,
    }}>
      <div style={{
        maxWidth: 1180, margin: "0 auto", padding: "13px 22px", display: "flex",
        alignItems: "center", justifyContent: "space-between",
      }}>
        <div style={{ cursor: "pointer" }} onClick={() => setView("landing")}><Logo t={t} /></div>

        {!isDashboard && (
          <div className="fb-nav-links" style={{ display: "flex", gap: 28, alignItems: "center" }}>
            {["How it works", "For NGOs", "For Donors", "About"].map((l) => (
              <span key={l} style={{ fontSize: 14.5, color: t.textMuted, cursor: "pointer", fontWeight: 500 }}>{l}</span>
            ))}
          </div>
        )}

        <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
          <button onClick={() => setDark(!dark)} aria-label="Toggle dark mode" style={{
            width: 38, height: 38, borderRadius: 11, border: `1px solid ${t.border}`, background: t.cardSolid,
            display: "flex", alignItems: "center", justifyContent: "center", cursor: "pointer", color: t.text,
          }}>
            {dark ? <Sun size={16} /> : <Moon size={16} />}
          </button>
          {!isDashboard ? (
            <>
              <button className="fb-btn-ghost" onClick={() => setView("login")} style={btnGhost(t)}>Log in</button>
              <button className="fb-hide-sm" onClick={() => setView("register")} style={btnSolid(t)}>Get started</button>
            </>
          ) : (
            <button onClick={() => setView("landing")} style={btnGhost(t)}>
              <LogOut size={14} style={{ marginRight: 6, verticalAlign: -2 }} />Exit
            </button>
          )}
        </div>
      </div>
    </div>
  );
}

const btnSolid = (t) => ({
  background: `linear-gradient(135deg, ${t.green}, ${t.greenDark})`, color: "#fff", border: "none",
  padding: "10px 20px", borderRadius: 12, fontWeight: 600, fontSize: 14, cursor: "pointer", boxShadow: t.shadow,
});
const btnGhost = (t) => ({
  background: "transparent", color: t.text, border: `1px solid ${t.border}`,
  padding: "10px 18px", borderRadius: 12, fontWeight: 600, fontSize: 14, cursor: "pointer",
});
const btnAccent = (t) => ({
  background: t.orange, color: "#fff", border: "none",
  padding: "10px 20px", borderRadius: 12, fontWeight: 600, fontSize: 14, cursor: "pointer", boxShadow: t.shadow,
});

/* =========================================================
   HERO — signature "bridge" animation
   ========================================================= */

function BridgeIllustration({ t }) {
  return (
    <svg viewBox="0 0 420 200" style={{ width: "100%", maxWidth: 460 }}>
      <defs>
        <linearGradient id="fb-arc" x1="0" y1="0" x2="1" y2="0">
          <stop offset="0%" stopColor={t.green} />
          <stop offset="100%" stopColor={t.orange} />
        </linearGradient>
      </defs>
      <path d="M 40 150 Q 210 20 380 150" fill="none" stroke={t.border} strokeWidth="3" strokeDasharray="2 10" strokeLinecap="round" />
      <motion.path
        d="M 40 150 Q 210 20 380 150" fill="none" stroke="url(#fb-arc)" strokeWidth="3" strokeLinecap="round"
        strokeDasharray="1 1000" initial={{ pathLength: 0 }} animate={{ pathLength: 1 }}
        transition={{ duration: 2.2, ease: "easeInOut" }}
      />
      <motion.circle r="7" fill={t.orange}
        animate={{ offsetDistance: ["0%", "100%"] }}
        transition={{ duration: 3, repeat: Infinity, ease: "linear", repeatDelay: 0.6 }}
        style={{ offsetPath: "path('M 40 150 Q 210 20 380 150')" }}
      />
      <g transform="translate(12,128)">
        <circle r="26" fill={t.greenSoft} />
        <foreignObject x="-13" y="-13" width="26" height="26">
          <div style={{ display: "flex", alignItems: "center", justifyContent: "center", width: "100%", height: "100%" }}>
            <Building2 size={18} color={t.green} />
          </div>
        </foreignObject>
      </g>
      <text x="12" y="182" textAnchor="middle" fontSize="11" fill={t.textMuted} fontFamily="Inter">Donor</text>
      <g transform="translate(408,128)">
        <circle r="26" fill={t.orangeSoft} />
        <foreignObject x="-13" y="-13" width="26" height="26">
          <div style={{ display: "flex", alignItems: "center", justifyContent: "center", width: "100%", height: "100%" }}>
            <Heart size={18} color={t.orange} />
          </div>
        </foreignObject>
      </g>
      <text x="408" y="182" textAnchor="middle" fontSize="11" fill={t.textMuted} fontFamily="Inter">NGO</text>
    </svg>
  );
}

function Hero() {
  const { t, setView } = useApp();
  return (
    <div style={{ maxWidth: 1180, margin: "0 auto", padding: "64px 22px 40px", display: "grid", gridTemplateColumns: "1.1fr 0.9fr", gap: 40, alignItems: "center" }} className="fb-hero-grid">
      <div>
        <motion.div initial={{ opacity: 0, y: 14 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.6 }}
          style={{
            display: "inline-flex", alignItems: "center", gap: 7, padding: "6px 13px", borderRadius: 999,
            background: t.greenSoft, color: t.green, fontSize: 12.5, fontWeight: 600, marginBottom: 20,
          }}>
          <Sparkles size={13} /> Zero-waste, one meal at a time
        </motion.div>
        <motion.h1 initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.65, delay: 0.08 }}
          style={{ fontFamily: "'Sora', sans-serif", fontWeight: 700, fontSize: "clamp(32px, 4.6vw, 52px)", lineHeight: 1.08, letterSpacing: -1, color: t.text, margin: 0 }}>
          Connecting surplus food with those who need it
        </motion.h1>
        <motion.p initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.65, delay: 0.16 }}
          style={{ fontSize: 16.5, color: t.textMuted, lineHeight: 1.6, marginTop: 18, maxWidth: 520 }}>
          Reduce food waste by connecting restaurants, hotels, caterers and households
          with verified NGOs, orphanages and shelter homes — in real time.
        </motion.p>
        <motion.div initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.65, delay: 0.24 }}
          style={{ display: "flex", gap: 12, marginTop: 30, flexWrap: "wrap" }}>
          <button style={btnSolid(t)} onClick={() => setView("register")}>
            Donate Food <ArrowRight size={15} style={{ marginLeft: 6, verticalAlign: -2 }} />
          </button>
          <button style={btnAccent(t)} onClick={() => setView("register")}>Request Food</button>
        </motion.div>
      </div>
      <motion.div initial={{ opacity: 0, scale: 0.92 }} animate={{ opacity: 1, scale: 1 }} transition={{ duration: 0.7, delay: 0.2 }}
        style={{ display: "flex", justifyContent: "center" }}>
        <BridgeIllustration t={t} />
      </motion.div>
    </div>
  );
}

/* =========================================================
   STATS
   ========================================================= */

function StatsSection() {
  const { t } = useApp();
  const ref = useRef(null);
  const [inView, setInView] = useState(false);
  useEffect(() => {
    const obs = new IntersectionObserver(([e]) => e.isIntersecting && setInView(true), { threshold: 0.4 });
    if (ref.current) obs.observe(ref.current);
    return () => obs.disconnect();
  }, []);
  return (
    <div ref={ref} style={{ maxWidth: 1180, margin: "0 auto", padding: "10px 22px 60px" }}>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 16 }} className="fb-stats-grid">
        {STATS.map((s, i) => {
          const Icon = s.icon;
          return <StatCard key={i} s={s} Icon={Icon} t={t} inView={inView} i={i} />;
        })}
      </div>
    </div>
  );
}

function StatCard({ s, Icon, t, inView, i }) {
  const val = useCountUp(s.value, 1500, inView);
  return (
    <motion.div initial={{ opacity: 0, y: 16 }} animate={inView ? { opacity: 1, y: 0 } : {}} transition={{ duration: 0.5, delay: i * 0.08 }}
      style={{
        background: t.card, backdropFilter: "blur(10px)", border: `1px solid ${t.border}`, borderRadius: 16,
        padding: "20px 18px", boxShadow: t.shadow,
      }}>
      <Icon size={20} color={t.green} />
      <div style={{ fontFamily: "'JetBrains Mono', monospace", fontSize: 26, fontWeight: 700, color: t.text, marginTop: 12 }}>
        {val.toLocaleString()}{s.suffix}
      </div>
      <div style={{ fontSize: 13, color: t.textMuted, marginTop: 4 }}>{s.label}</div>
    </motion.div>
  );
}

/* =========================================================
   HOW IT WORKS
   ========================================================= */

function HowItWorks() {
  const { t } = useApp();
  return (
    <div style={{ maxWidth: 1180, margin: "0 auto", padding: "20px 22px 80px" }}>
      <div style={{ textAlign: "center", marginBottom: 44 }}>
        <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: "clamp(24px,3vw,34px)", fontWeight: 700, color: t.text, margin: 0 }}>
          How it works
        </h2>
        <p style={{ color: t.textMuted, marginTop: 8 }}>Five steps from kitchen surplus to a served meal.</p>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(5, 1fr)", gap: 14 }} className="fb-steps-grid">
        {STEPS.map((s, i) => {
          const Icon = s.icon;
          return (
            <motion.div key={s.n} initial={{ opacity: 0, y: 20 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true, amount: 0.4 }}
              transition={{ duration: 0.5, delay: i * 0.07 }}
              style={{
                background: t.card, border: `1px solid ${t.border}`, borderRadius: 16, padding: "22px 16px",
                boxShadow: t.shadow, position: "relative",
              }}>
              <div style={{ fontFamily: "'JetBrains Mono', monospace", fontSize: 12, color: t.orange, fontWeight: 700 }}>{s.n}</div>
              <div style={{
                width: 40, height: 40, borderRadius: 11, background: t.greenSoft, display: "flex", alignItems: "center",
                justifyContent: "center", margin: "12px 0",
              }}>
                <Icon size={19} color={t.green} />
              </div>
              <div style={{ fontWeight: 700, fontSize: 15, color: t.text, fontFamily: "'Sora', sans-serif" }}>{s.title}</div>
              <div style={{ fontSize: 13, color: t.textMuted, marginTop: 6, lineHeight: 1.5 }}>{s.desc}</div>
            </motion.div>
          );
        })}
      </div>
    </div>
  );
}

/* =========================================================
   FOOTER
   ========================================================= */

function Footer() {
  const { t } = useApp();
  return (
    <div style={{ borderTop: `1px solid ${t.border}`, marginTop: 20 }}>
      <div style={{
        maxWidth: 1180, margin: "0 auto", padding: "40px 22px 26px", display: "flex",
        justifyContent: "space-between", flexWrap: "wrap", gap: 30,
      }}>
        <div style={{ maxWidth: 280 }}>
          <Logo t={t} />
          <p style={{ color: t.textMuted, fontSize: 13, lineHeight: 1.6, marginTop: 12 }}>
            A bridge between surplus and need — built for restaurants, caterers, NGOs and care homes across Chennai and beyond.
          </p>
        </div>
        {[
          { h: "Platform", items: ["How it works", "For Donors", "For NGOs", "Emergency Request"] },
          { h: "Company", items: ["About Us", "Blog", "Careers", "Contact"] },
          { h: "Legal", items: ["Privacy Policy", "Terms", "FAQ"] },
        ].map((col) => (
          <div key={col.h}>
            <div style={{ fontWeight: 700, fontSize: 13.5, color: t.text, marginBottom: 12 }}>{col.h}</div>
            {col.items.map((it) => (
              <div key={it} style={{ fontSize: 13, color: t.textMuted, marginBottom: 8, cursor: "pointer" }}>{it}</div>
            ))}
          </div>
        ))}
      </div>
      <div style={{ textAlign: "center", padding: "16px 22px", fontSize: 12, color: t.textMuted, borderTop: `1px solid ${t.border}` }}>
        © 2026 FoodBridge. Built to redistribute, not waste.
      </div>
    </div>
  );
}

/* =========================================================
   LANDING PAGE
   ========================================================= */

function Landing() {
  return (
    <>
      <Hero />
      <StatsSection />
      <HowItWorks />
      <Footer />
    </>
  );
}

/* =========================================================
   AUTH — Login / Register / OTP
   ========================================================= */

function AuthCard({ children }) {
  const { t } = useApp();
  return (
    <div style={{ minHeight: "calc(100vh - 66px)", display: "flex", alignItems: "center", justifyContent: "center", padding: 24 }}>
      <motion.div initial={{ opacity: 0, y: 18 }} animate={{ opacity: 1, y: 0 }} transition={{ duration: 0.45 }}
        style={{
          width: "100%", maxWidth: 420, background: t.card, backdropFilter: "blur(12px)", border: `1px solid ${t.border}`,
          borderRadius: 20, padding: 32, boxShadow: t.shadow,
        }}>
        {children}
      </motion.div>
    </div>
  );
}

function Field({ label, type = "text", placeholder, t }) {
  return (
    <div style={{ marginBottom: 16 }}>
      <label style={{ fontSize: 13, fontWeight: 600, color: t.text, display: "block", marginBottom: 6 }}>{label}</label>
      <input type={type} placeholder={placeholder} style={{
        width: "100%", padding: "11px 13px", borderRadius: 11, border: `1px solid ${t.border}`,
        background: t.bgAlt, color: t.text, fontSize: 14, outline: "none", boxSizing: "border-box",
      }} />
    </div>
  );
}

function Login() {
  const { t, setView, pushToast } = useApp();
  return (
    <AuthCard>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 24, fontWeight: 700, color: t.text, margin: "0 0 4px" }}>Welcome back</h2>
      <p style={{ color: t.textMuted, fontSize: 13.5, margin: "0 0 24px" }}>Log in to manage your donations or requests.</p>
      <Field label="Email address" placeholder="you@example.com" t={t} />
      <Field label="Password" type="password" placeholder="••••••••" t={t} />
      <div style={{ textAlign: "right", marginBottom: 18 }}>
        <span style={{ fontSize: 12.5, color: t.green, cursor: "pointer", fontWeight: 600 }} onClick={() => setView("forgot")}>Forgot password?</span>
      </div>
      <button style={{ ...btnSolid(t), width: "100%" }} onClick={() => { pushToast("Logged in successfully. Welcome back!"); setView("roleselect"); }}>
        Log in
      </button>
      <p style={{ textAlign: "center", fontSize: 13, color: t.textMuted, marginTop: 18 }}>
        New here? <span style={{ color: t.green, fontWeight: 600, cursor: "pointer" }} onClick={() => setView("register")}>Create an account</span>
      </p>
    </AuthCard>
  );
}

function Forgot() {
  const { t, setView, pushToast } = useApp();
  return (
    <AuthCard>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 22, fontWeight: 700, color: t.text, margin: "0 0 4px" }}>Reset password</h2>
      <p style={{ color: t.textMuted, fontSize: 13.5, margin: "0 0 24px" }}>We'll send a reset code to your registered email.</p>
      <Field label="Email address" placeholder="you@example.com" t={t} />
      <button style={{ ...btnSolid(t), width: "100%" }} onClick={() => { pushToast("Reset code sent to your email."); setView("otp"); }}>
        Send reset code
      </button>
      <p style={{ textAlign: "center", fontSize: 13, color: t.textMuted, marginTop: 18 }}>
        <span style={{ color: t.green, fontWeight: 600, cursor: "pointer" }} onClick={() => setView("login")}>Back to login</span>
      </p>
    </AuthCard>
  );
}

function OTP() {
  const { t, setView, pushToast } = useApp();
  const [digits, setDigits] = useState(["", "", "", ""]);
  return (
    <AuthCard>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 22, fontWeight: 700, color: t.text, margin: "0 0 4px" }}>Verify your number</h2>
      <p style={{ color: t.textMuted, fontSize: 13.5, margin: "0 0 24px" }}>Enter the 4-digit code sent to your phone.</p>
      <div style={{ display: "flex", gap: 10, marginBottom: 20 }}>
        {digits.map((d, i) => (
          <input key={i} maxLength={1} value={d} onChange={(e) => {
            const v = e.target.value.replace(/\D/g, "");
            setDigits((prev) => prev.map((p, idx) => (idx === i ? v : p)));
          }} style={{
            width: "100%", textAlign: "center", fontSize: 20, fontWeight: 700, padding: "12px 0",
            borderRadius: 11, border: `1px solid ${t.border}`, background: t.bgAlt, color: t.text,
          }} />
        ))}
      </div>
      <button style={{ ...btnSolid(t), width: "100%" }} onClick={() => { pushToast("Account verified successfully."); setView("roleselect"); }}>
        Verify
      </button>
      <p style={{ textAlign: "center", fontSize: 12.5, color: t.textMuted, marginTop: 16 }}>
        Didn't get a code? <span style={{ color: t.green, fontWeight: 600, cursor: "pointer" }}>Resend</span>
      </p>
    </AuthCard>
  );
}

const ROLES = [
  { id: "donor", label: "Restaurant / Hotel", icon: Building2 },
  { id: "donor", label: "Caterer", icon: Utensils },
  { id: "donor", label: "Event Organizer", icon: Sparkles },
  { id: "donor", label: "Individual Donor", icon: Heart },
  { id: "ngo", label: "NGO", icon: ShieldCheck },
  { id: "ngo", label: "Orphanage", icon: Users },
  { id: "ngo", label: "Old Age Home", icon: Users },
  { id: "ngo", label: "Shelter Home", icon: Users },
  { id: "ngo", label: "Disability Care Home", icon: Heart },
];

function RoleSelect() {
  const { t, setView, setRole, pushToast } = useApp();
  return (
    <div style={{ maxWidth: 780, margin: "0 auto", padding: "56px 22px" }}>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 26, fontWeight: 700, color: t.text, textAlign: "center", margin: "0 0 6px" }}>
        Who are you signing in as?
      </h2>
      <p style={{ textAlign: "center", color: t.textMuted, marginBottom: 32, fontSize: 14 }}>Choose the dashboard that matches your role.</p>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(3, 1fr)", gap: 14 }} className="fb-role-grid">
        {ROLES.map((r) => {
          const Icon = r.icon;
          return (
            <div key={r.label} onClick={() => { setRole(r.id); pushToast(`Signed in as ${r.label}.`); setView(r.id); }}
              style={{
                background: t.card, border: `1px solid ${t.border}`, borderRadius: 16, padding: "22px 16px",
                textAlign: "center", cursor: "pointer", boxShadow: t.shadow, transition: "transform .15s",
              }}
              onMouseEnter={(e) => (e.currentTarget.style.transform = "translateY(-3px)")}
              onMouseLeave={(e) => (e.currentTarget.style.transform = "translateY(0)")}>
              <div style={{
                width: 44, height: 44, borderRadius: 12, background: t.greenSoft, display: "flex", alignItems: "center",
                justifyContent: "center", margin: "0 auto 12px",
              }}>
                <Icon size={20} color={t.green} />
              </div>
              <div style={{ fontWeight: 600, fontSize: 13.5, color: t.text }}>{r.label}</div>
            </div>
          );
        })}
      </div>
    </div>
  );
}

function Register() {
  const { t, setView } = useApp();
  return (
    <AuthCard>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 24, fontWeight: 700, color: t.text, margin: "0 0 4px" }}>Create your account</h2>
      <p style={{ color: t.textMuted, fontSize: 13.5, margin: "0 0 24px" }}>Join as a donor or a receiving organization.</p>
      <Field label="Full name / Organization name" placeholder="e.g. Green Leaf Hotel" t={t} />
      <Field label="Email address" placeholder="you@example.com" t={t} />
      <Field label="Phone number" placeholder="+91 98765 43210" t={t} />
      <Field label="Password" type="password" placeholder="••••••••" t={t} />
      <button style={{ ...btnSolid(t), width: "100%", marginTop: 4 }} onClick={() => setView("otp")}>
        Continue <ChevronRight size={15} style={{ verticalAlign: -2 }} />
      </button>
      <p style={{ textAlign: "center", fontSize: 13, color: t.textMuted, marginTop: 18 }}>
        Already registered? <span style={{ color: t.green, fontWeight: 600, cursor: "pointer" }} onClick={() => setView("login")}>Log in</span>
      </p>
    </AuthCard>
  );
}

/* =========================================================
   DASHBOARD SHELL
   ========================================================= */

function Sidebar({ items, active, setActive }) {
  const { t } = useApp();
  return (
    <div style={{
      width: 230, flexShrink: 0, borderRight: `1px solid ${t.border}`, padding: "22px 12px",
      minHeight: "calc(100vh - 66px)",
    }} className="fb-sidebar">
      {items.map((it) => {
        const Icon = it.icon;
        const isActive = active === it.key;
        return (
          <div key={it.key} onClick={() => setActive(it.key)} style={{
            display: "flex", alignItems: "center", gap: 11, padding: "11px 13px", borderRadius: 12,
            cursor: "pointer", marginBottom: 4, background: isActive ? t.greenSoft : "transparent",
            color: isActive ? t.green : t.textMuted, fontWeight: isActive ? 700 : 500, fontSize: 13.8,
          }}>
            <Icon size={16} /> {it.label}
          </div>
        );
      })}
    </div>
  );
}

function DashHeader({ title, subtitle }) {
  const { t } = useApp();
  return (
    <div style={{ marginBottom: 24 }}>
      <h2 style={{ fontFamily: "'Sora', sans-serif", fontSize: 23, fontWeight: 700, color: t.text, margin: 0 }}>{title}</h2>
      {subtitle && <p style={{ color: t.textMuted, fontSize: 13.5, marginTop: 4 }}>{subtitle}</p>}
    </div>
  );
}

function Card({ children, style }) {
  const { t } = useApp();
  return (
    <div style={{ background: t.card, border: `1px solid ${t.border}`, borderRadius: 16, padding: 20, boxShadow: t.shadow, ...style }}>
      {children}
    </div>
  );
}

/* =========================================================
   DONOR DASHBOARD
   ========================================================= */

function DonorOverview() {
  const { t } = useApp();
  const cards = [
    { label: "Total Meals Donated", value: "2,140", icon: Utensils },
    { label: "Active Donations", value: "3", icon: Package },
    { label: "NGOs Served", value: "18", icon: Heart },
    { label: "This Month", value: "312 meals", icon: TrendingUp },
  ];
  return (
    <>
      <DashHeader title="Overview" subtitle="Your donation activity at a glance." />
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 14, marginBottom: 22 }} className="fb-cards-grid">
        {cards.map((c) => {
          const Icon = c.icon;
          return (
            <Card key={c.label}>
              <Icon size={18} color={t.green} />
              <div style={{ fontFamily: "'JetBrains Mono', monospace", fontSize: 22, fontWeight: 700, color: t.text, marginTop: 10 }}>{c.value}</div>
              <div style={{ fontSize: 12.5, color: t.textMuted, marginTop: 3 }}>{c.label}</div>
            </Card>
          );
        })}
      </div>
      <Card>
        <div style={{ fontWeight: 700, color: t.text, marginBottom: 14, fontFamily: "'Sora', sans-serif" }}>Recent donations</div>
        <DonationTable rows={DONOR_DONATIONS.slice(0, 3)} t={t} />
      </Card>
    </>
  );
}

function DonationTable({ rows, t }) {
  return (
    <div style={{ overflowX: "auto" }}>
      <table style={{ width: "100%", borderCollapse: "collapse", minWidth: 560 }}>
        <thead>
          <tr style={{ textAlign: "left", fontSize: 12, color: t.textMuted }}>
            <th style={{ padding: "8px 10px", fontWeight: 600 }}>ID</th>
            <th style={{ padding: "8px 10px", fontWeight: 600 }}>Food</th>
            <th style={{ padding: "8px 10px", fontWeight: 600 }}>Meals</th>
            <th style={{ padding: "8px 10px", fontWeight: 600 }}>Recipient</th>
            <th style={{ padding: "8px 10px", fontWeight: 600 }}>Status</th>
          </tr>
        </thead>
        <tbody>
          {rows.map((r) => (
            <tr key={r.id} style={{ borderTop: `1px solid ${t.border}` }}>
              <td style={{ padding: "10px", fontSize: 12.5, color: t.textMuted, fontFamily: "'JetBrains Mono', monospace" }}>{r.id}</td>
              <td style={{ padding: "10px", fontSize: 13.5, color: t.text, fontWeight: 600 }}>{r.name}</td>
              <td style={{ padding: "10px", fontSize: 13.5, color: t.text }}>{r.meals}</td>
              <td style={{ padding: "10px", fontSize: 13, color: t.textMuted }}>{r.ngo}</td>
              <td style={{ padding: "10px" }}><StatusChip status={r.status} t={t} /></td>
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}

function CreateDonation() {
  const { t, pushToast, setDonorTab } = useApp();
  const [imgAdded, setImgAdded] = useState(false);
  return (
    <>
      <DashHeader title="Create Food Donation" subtitle="List your surplus food for nearby NGOs to request." />
      <Card style={{ maxWidth: 720 }}>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 16 }} className="fb-form-grid">
          <Field label="Food Name" placeholder="e.g. Vegetable Biryani" t={t} />
          <div style={{ marginBottom: 16 }}>
            <label style={{ fontSize: 13, fontWeight: 600, color: t.text, display: "block", marginBottom: 6 }}>Food Type</label>
            <div style={{ display: "flex", gap: 8 }}>
              {["Veg", "Non-Veg"].map((v) => (
                <div key={v} style={{
                  flex: 1, textAlign: "center", padding: "10px 0", borderRadius: 11, border: `1px solid ${t.border}`,
                  fontSize: 13.5, fontWeight: 600, color: t.text, cursor: "pointer", background: t.bgAlt,
                }}>{v}</div>
              ))}
            </div>
          </div>
          <Field label="Quantity (kg)" placeholder="e.g. 12" t={t} />
          <Field label="Approx. Meals" placeholder="e.g. 40" t={t} />
          <Field label="Prepared Time" type="time" t={t} />
          <Field label="Expiry Time" type="time" t={t} />
        </div>
        <Field label="Pickup Address" placeholder="Building, street, area, city" t={t} />
        <div style={{
          border: `1.5px dashed ${t.border}`, borderRadius: 14, height: 130, display: "flex", alignItems: "center",
          justifyContent: "center", marginBottom: 16, background: t.bgAlt,
        }}>
          <MapPin size={22} color={t.textMuted} />
          <span style={{ marginLeft: 8, color: t.textMuted, fontSize: 13 }}>Map location placeholder</span>
        </div>
        <div onClick={() => setImgAdded(true)} style={{
          border: `1.5px dashed ${t.border}`, borderRadius: 14, padding: "22px 16px", textAlign: "center",
          marginBottom: 16, cursor: "pointer", background: t.bgAlt,
        }}>
          <Camera size={20} color={t.textMuted} style={{ marginBottom: 6 }} />
          <div style={{ fontSize: 13, color: t.textMuted }}>{imgAdded ? "2 photos attached ✓" : "Click to upload food images"}</div>
        </div>
        <div style={{ marginBottom: 16 }}>
          <label style={{ fontSize: 13, fontWeight: 600, color: t.text, display: "block", marginBottom: 6 }}>Special Instructions</label>
          <textarea placeholder="e.g. Please bring insulated containers" rows={3} style={{
            width: "100%", padding: "11px 13px", borderRadius: 11, border: `1px solid ${t.border}`,
            background: t.bgAlt, color: t.text, fontSize: 14, outline: "none", boxSizing: "border-box", resize: "vertical",
          }} />
        </div>
        <div style={{ display: "flex", alignItems: "center", justifyContent: "space-between", marginBottom: 20 }}>
          <span style={{ fontSize: 13.5, fontWeight: 600, color: t.text }}>Availability status</span>
          <StatusChip status="Pending" t={t} />
        </div>
        <button style={btnSolid(t)} onClick={() => { pushToast("Donation submitted — nearby NGOs have been notified."); setDonorTab("history"); }}>
          <Send size={14} style={{ marginRight: 7, verticalAlign: -2 }} /> Submit Donation
        </button>
      </Card>
    </>
  );
}

function DonorHistory() {
  const { t } = useApp();
  const [filter, setFilter] = useState("All");
  const filtered = filter === "All" ? DONOR_DONATIONS : DONOR_DONATIONS.filter((d) => d.status === filter);
  return (
    <>
      <DashHeader title="Donation History" subtitle="Track every donation from submission to delivery." />
      <div style={{ display: "flex", gap: 8, marginBottom: 16 }}>
        {["All", "Pending", "Accepted", "Completed"].map((f) => (
          <div key={f} onClick={() => setFilter(f)} style={{
            padding: "7px 14px", borderRadius: 999, fontSize: 12.5, fontWeight: 600, cursor: "pointer",
            background: filter === f ? t.green : t.card, color: filter === f ? "#fff" : t.textMuted,
            border: `1px solid ${filter === f ? t.green : t.border}`,
          }}>{f}</div>
        ))}
      </div>
      <Card><DonationTable rows={filtered} t={t} /></Card>
    </>
  );
}

function DonorAnalytics() {
  const { t } = useApp();
  const COLORS = [t.green, t.orange];
  return (
    <>
      <DashHeader title="Analytics" subtitle="Your donation trends over the past week." />
      <div style={{ display: "grid", gridTemplateColumns: "1.4fr 1fr", gap: 16 }} className="fb-analytics-grid">
        <Card>
          <div style={{ fontWeight: 700, color: t.text, marginBottom: 14, fontFamily: "'Sora', sans-serif" }}>Meals donated this week</div>
          <ResponsiveContainer width="100%" height={230}>
            <AreaChart data={ANALYTICS_WEEK}>
              <defs>
                <linearGradient id="fillMeals" x1="0" y1="0" x2="0" y2="1">
                  <stop offset="0%" stopColor={t.green} stopOpacity={0.35} />
                  <stop offset="100%" stopColor={t.green} stopOpacity={0} />
                </linearGradient>
              </defs>
              <CartesianGrid strokeDasharray="3 3" stroke={t.border} vertical={false} />
              <XAxis dataKey="day" tick={{ fontSize: 12, fill: t.textMuted }} axisLine={false} tickLine={false} />
              <YAxis tick={{ fontSize: 12, fill: t.textMuted }} axisLine={false} tickLine={false} />
              <Tooltip contentStyle={{ borderRadius: 10, border: `1px solid ${t.border}` }} />
              <Area type="monotone" dataKey="meals" stroke={t.green} fill="url(#fillMeals)" strokeWidth={2.5} />
            </AreaChart>
          </ResponsiveContainer>
        </Card>
        <Card>
          <div style={{ fontWeight: 700, color: t.text, marginBottom: 14, fontFamily: "'Sora', sans-serif" }}>Veg vs Non-Veg</div>
          <ResponsiveContainer width="100%" height={230}>
            <PieChart>
              <Pie data={DONATION_SPLIT} dataKey="value" nameKey="name" innerRadius={55} outerRadius={80} paddingAngle={4}>
                {DONATION_SPLIT.map((d, i) => <Cell key={d.name} fill={COLORS[i]} />)}
              </Pie>
              <Tooltip contentStyle={{ borderRadius: 10, border: `1px solid ${t.border}` }} />
            </PieChart>
          </ResponsiveContainer>
        </Card>
      </div>
    </>
  );
}

function DonorDashboard() {
  const { t } = useApp();
  const [tab, setTab] = useState("overview");
  const items = [
    { key: "overview", label: "Overview", icon: LayoutDashboard },
    { key: "create", label: "Create Donation", icon: PlusCircle },
    { key: "history", label: "Donation History", icon: History },
    { key: "analytics", label: "Analytics", icon: BarChart3 },
  ];
  return (
    <AppCtx.Provider value={{ ...useApp(), setDonorTab: setTab }}>
      <div style={{ display: "flex" }}>
        <Sidebar items={items} active={tab} setActive={setTab} />
        <div style={{ flex: 1, padding: "26px 28px", minWidth: 0 }}>
          {tab === "overview" && <DonorOverview />}
          {tab === "create" && <CreateDonation />}
          {tab === "history" && <DonorHistory />}
          {tab === "analytics" && <DonorAnalytics />}
        </div>
      </div>
    </AppCtx.Provider>
  );
}

/* =========================================================
   NGO DASHBOARD
   ========================================================= */

function NGONearby() {
  const { t, pushToast } = useApp();
  const [q, setQ] = useState("");
  const [typeFilter, setTypeFilter] = useState("All");
  const filtered = NEARBY_DONATIONS.filter((d) =>
    (typeFilter === "All" || d.type === typeFilter) && d.name.toLowerCase().includes(q.toLowerCase())
  );
  return (
    <>
      <DashHeader title="Nearby Donations" subtitle="Available food from donors near you, updated in real time." />
      <div style={{ display: "flex", gap: 10, marginBottom: 18, flexWrap: "wrap" }}>
        <div style={{
          display: "flex", alignItems: "center", gap: 8, background: t.card, border: `1px solid ${t.border}`,
          borderRadius: 12, padding: "9px 13px", flex: 1, minWidth: 200,
        }}>
          <Search size={15} color={t.textMuted} />
          <input value={q} onChange={(e) => setQ(e.target.value)} placeholder="Search available food..." style={{
            border: "none", outline: "none", background: "transparent", fontSize: 13.5, color: t.text, width: "100%",
          }} />
        </div>
        {["All", "Veg", "Non-Veg"].map((f) => (
          <div key={f} onClick={() => setTypeFilter(f)} style={{
            padding: "9px 15px", borderRadius: 12, fontSize: 12.5, fontWeight: 600, cursor: "pointer",
            background: typeFilter === f ? t.green : t.card, color: typeFilter === f ? "#fff" : t.textMuted,
            border: `1px solid ${typeFilter === f ? t.green : t.border}`, whiteSpace: "nowrap",
          }}>{f}</div>
        ))}
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(2, 1fr)", gap: 14 }} className="fb-cards-grid-2">
        {filtered.map((d) => (
          <Card key={d.id}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
              <div>
                <div style={{ fontWeight: 700, color: t.text, fontSize: 15 }}>{d.name}</div>
                <div style={{ fontSize: 12.5, color: t.textMuted, marginTop: 3 }}>{d.donor}</div>
              </div>
              <StatusChip status={d.type === "Veg" ? "Completed" : "Pending"} t={t} />
            </div>
            <div style={{ display: "flex", gap: 14, marginTop: 14, fontSize: 12.5, color: t.textMuted }}>
              <span><MapPin size={13} style={{ verticalAlign: -2 }} /> {d.distance}</span>
              <span><Package size={13} style={{ verticalAlign: -2 }} /> {d.meals} meals</span>
              <span><Clock size={13} style={{ verticalAlign: -2 }} /> {d.expires}</span>
            </div>
            <button style={{ ...btnSolid(t), width: "100%", marginTop: 16, padding: "9px 0" }}
              onClick={() => pushToast(`Request sent for "${d.name}" — awaiting donor confirmation.`)}>
              Request Food
            </button>
          </Card>
        ))}
        {filtered.length === 0 && <div style={{ color: t.textMuted, fontSize: 13.5 }}>No donations match your filters.</div>}
      </div>
    </>
  );
}

function NGOTrack() {
  const { t } = useApp();
  const stages = ["Requested", "Accepted", "Picked Up", "Delivered"];
  const current = 2;
  return (
    <>
      <DashHeader title="Track Pickup" subtitle="Live status of your active food requests." />
      <Card style={{ maxWidth: 640 }}>
        <div style={{ fontWeight: 700, color: t.text, marginBottom: 4, fontFamily: "'Sora', sans-serif" }}>Mutton Biryani — Royal Feast Caterers</div>
        <div style={{ fontSize: 12.5, color: t.textMuted, marginBottom: 22 }}>45 meals · Request FB-2090</div>
        <div style={{ display: "flex", alignItems: "center", marginBottom: 22 }}>
          {stages.map((s, i) => (
            <React.Fragment key={s}>
              <div style={{ display: "flex", flexDirection: "column", alignItems: "center", flex: "0 0 auto" }}>
                <div style={{
                  width: 30, height: 30, borderRadius: 999, display: "flex", alignItems: "center", justifyContent: "center",
                  background: i <= current ? t.green : t.card, border: `1px solid ${i <= current ? t.green : t.border}`,
                }}>
                  {i <= current ? <CheckCircle2 size={15} color="#fff" /> : <Circle size={15} color={t.textMuted} />}
                </div>
                <span style={{ fontSize: 11, color: i <= current ? t.text : t.textMuted, marginTop: 6, textAlign: "center", width: 74 }}>{s}</span>
              </div>
              {i < stages.length - 1 && <div style={{ flex: 1, height: 2, background: i < current ? t.green : t.border, marginBottom: 18 }} />}
            </React.Fragment>
          ))}
        </div>
        <div style={{
          background: t.greenSoft, borderRadius: 12, padding: "12px 14px", display: "flex", alignItems: "center", gap: 10,
        }}>
          <Truck size={18} color={t.green} />
          <span style={{ fontSize: 13, color: t.text }}>Volunteer is 12 minutes away from pickup location.</span>
        </div>
      </Card>
    </>
  );
}

function NGOHistory() {
  const { t } = useApp();
  return (
    <>
      <DashHeader title="Donation History" subtitle="All food your organization has received." />
      <Card>
        <div style={{ overflowX: "auto" }}>
          <table style={{ width: "100%", borderCollapse: "collapse", minWidth: 520 }}>
            <thead>
              <tr style={{ textAlign: "left", fontSize: 12, color: t.textMuted }}>
                <th style={{ padding: "8px 10px" }}>ID</th>
                <th style={{ padding: "8px 10px" }}>Food</th>
                <th style={{ padding: "8px 10px" }}>Donor</th>
                <th style={{ padding: "8px 10px" }}>Meals</th>
                <th style={{ padding: "8px 10px" }}>Date</th>
                <th style={{ padding: "8px 10px" }}>Status</th>
              </tr>
            </thead>
            <tbody>
              {NGO_HISTORY.map((r) => (
                <tr key={r.id} style={{ borderTop: `1px solid ${t.border}` }}>
                  <td style={{ padding: "10px", fontSize: 12.5, color: t.textMuted, fontFamily: "'JetBrains Mono', monospace" }}>{r.id}</td>
                  <td style={{ padding: "10px", fontSize: 13.5, color: t.text, fontWeight: 600 }}>{r.name}</td>
                  <td style={{ padding: "10px", fontSize: 13, color: t.textMuted }}>{r.donor}</td>
                  <td style={{ padding: "10px", fontSize: 13.5, color: t.text }}>{r.meals}</td>
                  <td style={{ padding: "10px", fontSize: 13, color: t.textMuted }}>{r.date}</td>
                  <td style={{ padding: "10px" }}><StatusChip status={r.status} t={t} /></td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </Card>
    </>
  );
}

function NGOWishlist() {
  const { t } = useApp();
  const wish = [
    { name: "Bread & Sandwiches", note: "Notify when available within 3 km" },
    { name: "Rice-based meals", note: "Notify daily after 6 PM" },
  ];
  return (
    <>
      <DashHeader title="Wishlist" subtitle="Get notified the moment these become available." />
      <div style={{ display: "grid", gridTemplateColumns: "repeat(2, 1fr)", gap: 14 }} className="fb-cards-grid-2">
        {wish.map((w) => (
          <Card key={w.name}>
            <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
              <Star size={17} color={t.orange} fill={t.orange} />
              <div style={{ fontWeight: 700, color: t.text }}>{w.name}</div>
            </div>
            <div style={{ fontSize: 12.5, color: t.textMuted, marginTop: 8 }}>{w.note}</div>
          </Card>
        ))}
      </div>
    </>
  );
}

function NGONotifications() {
  const { t } = useApp();
  return (
    <>
      <DashHeader title="Notifications" subtitle="Everything happening with your requests." />
      <Card style={{ maxWidth: 620 }}>
        {NOTIFICATIONS.map((n, i) => (
          <div key={n.id} style={{
            display: "flex", gap: 12, padding: "13px 0", borderTop: i > 0 ? `1px solid ${t.border}` : "none",
          }}>
            <div style={{
              width: 34, height: 34, borderRadius: 10, background: t.greenSoft, display: "flex", alignItems: "center",
              justifyContent: "center", flexShrink: 0,
            }}>
              <Bell size={15} color={t.green} />
            </div>
            <div>
              <div style={{ fontSize: 13.5, color: t.text }}>{n.text}</div>
              <div style={{ fontSize: 11.5, color: t.textMuted, marginTop: 3 }}>{n.time}</div>
            </div>
          </div>
        ))}
      </Card>
    </>
  );
}

function NGODashboard() {
  const [tab, setTab] = useState("nearby");
  const items = [
    { key: "nearby", label: "Nearby Donations", icon: MapPin },
    { key: "track", label: "Track Pickup", icon: Truck },
    { key: "history", label: "Donation History", icon: History },
    { key: "wishlist", label: "Wishlist", icon: Star },
    { key: "notifications", label: "Notifications", icon: Bell },
  ];
  return (
    <div style={{ display: "flex" }}>
      <Sidebar items={items} active={tab} setActive={setTab} />
      <div style={{ flex: 1, padding: "26px 28px", minWidth: 0 }}>
        {tab === "nearby" && <NGONearby />}
        {tab === "track" && <NGOTrack />}
        {tab === "history" && <NGOHistory />}
        {tab === "wishlist" && <NGOWishlist />}
        {tab === "notifications" && <NGONotifications />}
      </div>
    </div>
  );
}

/* =========================================================
   ROOT APP
   ========================================================= */

export default function FoodBridgeApp() {
  const [dark, setDark] = useState(false);
  const [view, setView] = useState("landing");
  const [role, setRole] = useState(null);
  const [toasts, setToasts] = useState([]);

  const pushToast = (message) => {
    const id = Date.now() + Math.random();
    setToasts((prev) => [...prev, { id, message }]);
    setTimeout(() => setToasts((prev) => prev.filter((t) => t.id !== id)), 3800);
  };

  const t = dark ? THEME.dark : THEME.light;

  const ctx = { t, dark, setDark, view, setView, role, setRole, toasts, pushToast };

  return (
    <AppCtx.Provider value={ctx}>
      <div style={{
        minHeight: "100vh", background: t.bg, color: t.text, fontFamily: "'Inter', sans-serif",
        transition: "background .3s, color .3s",
      }}>
        <style>{`
          @import url('https://fonts.googleapis.com/css2?family=Sora:wght@600;700;800&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@500;700&display=swap');
          * { box-sizing: border-box; }
          body { margin: 0; }
          input:focus, textarea:focus { border-color: ${t.green} !important; }
          ::selection { background: ${t.greenSoft}; }
          @media (max-width: 860px) {
            .fb-nav-links { display: none !important; }
            .fb-hero-grid { grid-template-columns: 1fr !important; }
            .fb-stats-grid { grid-template-columns: repeat(2,1fr) !important; }
            .fb-steps-grid { grid-template-columns: repeat(2,1fr) !important; }
            .fb-role-grid { grid-template-columns: repeat(2,1fr) !important; }
            .fb-cards-grid { grid-template-columns: repeat(2,1fr) !important; }
            .fb-cards-grid-2 { grid-template-columns: 1fr !important; }
            .fb-analytics-grid { grid-template-columns: 1fr !important; }
            .fb-form-grid { grid-template-columns: 1fr !important; }
            .fb-sidebar { width: 70px !important; }
            .fb-sidebar span { display: none; }
            .fb-hide-sm { display: none !important; }
          }
        `}</style>
        <Navbar />
        <Toasts />
        <AnimatePresence mode="wait">
          <motion.div key={view} initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} transition={{ duration: 0.25 }}>
            {view === "landing" && <Landing />}
            {view === "login" && <Login />}
            {view === "register" && <Register />}
            {view === "forgot" && <Forgot />}
            {view === "otp" && <OTP />}
            {view === "roleselect" && <RoleSelect />}
            {view === "donor" && <DonorDashboard />}
            {view === "ngo" && <NGODashboard />}
          </motion.div>
        </AnimatePresence>
      </div>
    </AppCtx.Provider>
  );
}
