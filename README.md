# Ezz_store
For accessories 
function submit() {
    if (validate()) onPlace(form);
  }

  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center px-4">
      <div className="absolute inset-0 bg-black/70" onClick={onClose} />
      <div className="relative bg-[#1C1917] border border-[#BE9B5E]/25 rounded-sm w-full max-w-md p-6 max-h-[90vh] overflow-y-auto">
        <div className="flex items-center justify-between mb-4">
          <h2 className="text-[#F2ECE0] text-xl" style={{ fontFamily: "'Markazi Text', serif" }}>بيانات التوصيل</h2>
          <button onClick={onClose} className="text-[#A79C8C] hover:text-[#F2ECE0]"><X size={20} /></button>
        </div>

        <div className="flex flex-col gap-3">
          <Field label="الاسم بالكامل" value={form.name} error={errors.name}
            onChange={(v) => setForm({ ...form, name: v })} icon={<Sparkles size={14} />} />
          <Field label="رقم الموبايل" value={form.phone} error={errors.phone}
            onChange={(v) => setForm({ ...form, phone: v })} icon={<Phone size={14} />} type="tel" />
          <Field label="المدينة" value={form.city} error={errors.city}
            onChange={(v) => setForm({ ...form, city: v })} icon={<MapPin size={14} />} />
          <Field label="العنوان بالتفصيل" value={form.address} error={errors.address}
            onChange={(v) => setForm({ ...form, address: v })} icon={<MapPin size={14} />} textarea />

          <div className="mt-2 bg-[#262220] border border-[#F2ECE0]/10 rounded-sm p-3 text-sm text-[#A79C8C]">
            <div className="flex justify-between text-[#F2ECE0] mb-1">
              <span>إجمالي الطلب</span>
              <span className="text-[#BE9B5E]">{currency(total)}</span>
            </div>
            <div className="flex items-center gap-2 text-xs">
              <Check size={13} className="text-[#BE9B5E]" />
              الدفع عند الاستلام — تدفع نقدًا لما الطلب يوصلك
            </div>
          </div>

          <button
            onClick={submit}
            className="w-full bg-[#BE9B5E] text-[#1C1917] py-3 rounded-sm text-sm tracking-wide hover:bg-[#cbab77] transition-colors mt-2"
          >
            تأكيد الطلب — الدفع عند الاستلام
          </button>
        </div>
      </div>
    </div>
  );
}

function Field({ label, value, onChange, error, icon, type = "text", textarea }) {
  return (
    <label className="flex flex-col gap-1">
      <span className="text-xs text-[#A79C8C]">{label}</span>
      <div className={`flex items-start gap-2 bg-[#262220] border rounded-sm px-3 py-2.5 ${error ? "border-[#B8697A]" : "border-[#F2ECE0]/10 focus-within:border-[#BE9B5E]/60"}`}>
        <span className="text-[#BE9B5E] mt-0.5">{icon}</span>
        {textarea ? (
          <textarea
            value={value}
            onChange={(e) => onChange(e.target.value)}
            rows={2}
            className="bg-transparent outline-none text-[#F2ECE0] text-sm w-full resize-none placeholder:text-[#A79C8C]/50"
          />
        ) : (
          <input
            type={type}
            value={value}
            onChange={(e) => onChange(e.target.value)}
            className="bg-transparent outline-none text-[#F2ECE0] text-sm w-full placeholder:text-[#A79C8C]/50"
          />
        )}
      </div>
      {error && <span className="text-[11px] text-[#B8697A]">{error}</span>}
    </label>
  );
}

function SuccessScreen({ orderNo, onClose }) {
  return (
    <div className="fixed inset-0 z-50 flex items-center justify-center px-4">
      <div className="absolute inset-0 bg-black/80" />
      <div className="relative bg-[#1C1917] border border-[#BE9B5E]/30 rounded-sm w-full max-w-sm p-8 text-center flex flex-col items-center gap-4">
        <div className="w-14 h-14 rounded-full border-2 border-[#BE9B5E] flex items-center justify-center">
          <Check size={26} className="text-[#BE9B5E]" />
        </div>
        <h2 className="text-[#F2ECE0] text-xl" style={{ fontFamily: "'Markazi Text', serif" }}>تم تأكيد طلبك</h2>
        <p className="text-[#A79C8C] text-sm">
          رقم الطلب <span className="text-[#BE9B5E]">#{orderNo}</span>
          <br />
          هنتصل بيك قريب لتأكيد التوصيل، والدفع عند الاستلام.
        </p>
        <button
          onClick={onClose}
          className="mt-2 bg-[#BE9B5E] text-[#1C1917] px-6 py-2.5 rounded-sm text-sm hover:bg-[#cbab77] transition-colors"
        >
          متابعة التسوق
        </button>
      </div>
    </div>
  );
}

export default function AccessoriesStore() {
  const [activeCat, setActiveCat] = useState("all");
  const [cart, setCart] = useState([]);
  const [drawerOpen, setDrawerOpen] = useState(false);
  const [checkoutOpen, setCheckoutOpen] = useState(false);
  const [orderNo, setOrderNo] = useState(null);
  const [query, setQuery] = useState("");
  const [menuOpen, setMenuOpen] = useState(false);

  const filtered = useMemo(() => {
    return PRODUCTS.filter((p) => {
      const matchCat = activeCat === "all" || p.cat === activeCat;
      const matchQuery = p.name.includes(query);
      return matchCat && matchQuery;
    });
  }, [activeCat, query]);
