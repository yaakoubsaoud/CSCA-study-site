# CSCA-study-site
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>CSCA Study Site</title>
<meta name="claude:search" content="A study website for the China Scholastic Competency Assessment (CSCA) with a separate page for every Math and Physics lesson: formulas, tips and worked examples, plus a progress tracker. Also known as a revision guide or cheat sheet for the CSCA exam.">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600&family=Space+Grotesk:wght@500;700&display=swap">
<style>
:root{--bg:#F4F1EA;--sf:#fff;--ink:#14213D;--mu:#4A5268;--ln:#D9D3C5;--ma:#1F4FBF;--mt:#E8EEFC;--pa:#B93C0C;--pt:#FDEBDD;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#14161C;--sf:#1E212B;--ink:#EDEFF5;--mu:#A3A9BA;--ln:#343848;--ma:#8FB0FF;--mt:#1C2745;--pa:#FF9A6B;--pt:#3A2218}}
:root[data-theme="dark"]{--bg:#14161C;--sf:#1E212B;--ink:#EDEFF5;--mu:#A3A9BA;--ln:#343848;--ma:#8FB0FF;--mt:#1C2745;--pa:#FF9A6B;--pt:#3A2218}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--ink);font:16px/1.55 Inter,system-ui,sans-serif}
body[data-s=m]{--a:var(--ma);--t:var(--mt)}
body[data-s=p]{--a:var(--pa);--t:var(--pt)}
body[data-s=h]{--a:var(--ink);--t:var(--sf)}
.w{max-width:1100px;margin:0 auto;padding:0 20px}
header{padding:22px 0;display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;align-items:baseline}
.br{font:700 22px 'Space Grotesk',sans-serif;color:var(--ink);text-decoration:none}
#prog{color:var(--mu);font-size:14px;font-weight:600}
.lay{display:flex;gap:28px;align-items:flex-start;padding-bottom:60px}
#nav{width:270px;flex:none;display:flex;flex-direction:column;gap:2px}
.sh{font:700 13px Inter,sans-serif;letter-spacing:.12em;color:var(--mu);margin:14px 0 4px;text-transform:uppercase}
#nav a{padding:9px 12px;border-radius:10px;color:var(--ink);text-decoration:none;font-size:15px}
#nav a:hover{background:var(--sf)}
#nav a.on{background:var(--t);font-weight:600}
main{flex:1;min-width:0}
main a{color:var(--a)}
.tag{font-size:13px;font-weight:600;letter-spacing:.12em;color:var(--mu)}
h1{font:700 40px/1.1 'Space Grotesk',sans-serif;margin:6px 0 18px;color:var(--a)}
h3{font:700 19px 'Space Grotesk',sans-serif;margin:24px 0 6px}
ul{margin:0;padding-left:22px}
li{margin:6px 0;overflow-wrap:anywhere}
.ex{background:var(--t);border-radius:16px;padding:18px 22px;margin-top:26px}
.ex b{display:block;margin-bottom:4px}
.ex p{margin:0}
.bar{display:flex;gap:12px;align-items:center;flex-wrap:wrap;margin-top:26px}
button,.bn{font:600 15px Inter,sans-serif;padding:10px 18px;min-height:44px;border-radius:12px;border:0;background:var(--a);color:var(--bg);cursor:pointer;text-decoration:none;display:inline-flex;align-items:center}
.bn,main .bn{background:var(--sf);color:var(--ink);border:2px solid var(--ln)}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(260px,1fr));gap:16px;margin-top:20px}
.card{background:var(--sf);border-radius:16px;padding:20px;border:2px solid var(--ln)}
.card h2{margin:0 0 8px;font:700 26px 'Space Grotesk',sans-serif}
.card a{display:block;padding:6px 0;color:var(--ink)}
@media(max-width:800px){.lay{flex-direction:column;gap:12px}#nav{width:100%;flex-direction:row;overflow-x:auto;align-items:center;gap:6px}#nav a{white-space:nowrap;flex:none;border:2px solid var(--ln)}.sh{margin:0 4px;flex:none}h1{font-size:30px}}
</style>
</head>
<body data-s="h">
<div class="w">
<header><a class="br" href="#home">CSCA Study Site</a><span id="prog"></span></header>
<div class="lay"><nav id="nav" aria-label="Lessons"></nav><main id="main"></main></div>
</div>
<script>
var L=[
{id:'m-sets',s:'m',t:'Sets &amp; Inequalities',g:[
['Sets',['A∪B union · A∩B intersection · Aᶜ complement · A⊆B subset','|A∪B| = |A| + |B| − |A∩B|','De Morgan: (A∪B)ᶜ = Aᶜ∩Bᶜ and (A∩B)ᶜ = Aᶜ∪Bᶜ']],
['Inequalities',['Quadratic: factor, sketch the parabola, read the sign. For a>0, ax²+bx+c>0 outside the roots and <0 between them.','Rational: move everything to one side and make a sign table from the zeros of numerator and denominator. A zero of the denominator is never included.','Absolute value: |u|<k ⇔ −k<u<k · |u|>k ⇔ u<−k or u>k']]],
e:'x²−x−6 ≥ 0 → (x−3)(x+2) ≥ 0 → x ≤ −2 or x ≥ 3. And |2x−3|<5 → −1<x<4.'},
{id:'m-func',s:'m',t:'Functions, Exponentials &amp; Logs',g:[
['Basics',['Domain traps: denominator ≠ 0 · √( ) needs ≥ 0 · log/ln needs > 0','Even: f(−x)=f(x) (mirror in the y-axis) · Odd: f(−x)=−f(x) (symmetric about the origin)']],
['Powers &amp; logs',['aᵐ·aⁿ=aᵐ⁺ⁿ · (aᵐ)ⁿ=aᵐⁿ','log(MN)=log M+log N · log(M/N)=log M−log N · log Mᵏ=k·log M · logₐb = ln b / ln a','y=aˣ passes through (0,1); y=logₐx passes through (1,0). Both increase if a>1 and decrease if 0<a<1.']]],
e:'f(x)=√(x−1)+ln(4−x) needs x−1≥0 and 4−x>0, so the domain is [1, 4). And 4ˣ=8 ⇒ 2²ˣ=2³ ⇒ x=3/2.'},
{id:'m-trig',s:'m',t:'Trigonometry',g:[
['Identities',['sin²θ+cos²θ=1 · tanθ=sinθ/cosθ','sin2θ=2sinθcosθ · cos2θ=cos²θ−sin²θ=1−2sin²θ','sin(A±B)=sinAcosB±cosAsinB · cos(A±B)=cosAcosB∓sinAsinB']],
['Special angles (sin, cos, tan)',['0°: 0, 1, 0 · 30°: 1/2, √3/2, √3/3 · 45°: √2/2, √2/2, 1','60°: √3/2, 1/2, √3 · 90°: 1, 0, undefined']],
['Signs by quadrant',['Q1 all positive · Q2 only sin · Q3 only tan · Q4 only cos']]],
e:'sinθ=3/5 with θ in Q2 ⇒ cosθ=−4/5, tanθ=−3/4. If sinθ=1/3 then cos2θ=1−2/9=7/9.'},
{id:'m-seq',s:'m',t:'Sequences',g:[
['Arithmetic',['aₙ=a₁+(n−1)d','Sₙ=n(a₁+aₙ)/2']],
['Geometric',['aₙ=a₁rⁿ⁻¹','Sₙ=a₁(1−rⁿ)/(1−r), r≠1','Infinite sum a₁/(1−r) when |r|<1']]],
e:'a₃=7 and a₇=19 ⇒ d=3, a₁=1, S₁₀=10(2+27)/2=145. Geometric with a₁=3, r=2: S₅=3(2⁵−1)=93.'},
{id:'m-deriv',s:'m',t:'Derivatives',g:[
['Rules',['(xⁿ)′=nxⁿ⁻¹ · (eˣ)′=eˣ · (ln x)′=1/x · (sin x)′=cos x · (cos x)′=−sin x','(uv)′=u′v+uv′','Tangent at x₀: y−f(x₀)=f′(x₀)(x−x₀)']],
['Applications',['f′>0 ⇒ increasing · f′<0 ⇒ decreasing','f′ going from + to − ⇒ local maximum; from − to + ⇒ local minimum']]],
e:'f(x)=x³−6x²+9x ⇒ f′=3(x−1)(x−3). Increasing on (−∞,1) and (3,∞), decreasing on (1,3). Local max f(1)=4, local min f(3)=0.'},
{id:'m-geo',s:'m',t:'Lines, Circles &amp; Conics',g:[
['Lines',['Slope k=(y₂−y₁)/(x₂−x₁) · y−y₁=k(x−x₁)','Parallel: equal slopes · perpendicular: k₁k₂=−1','Distance from (x₀,y₀) to Ax+By+C=0: |Ax₀+By₀+C| / √(A²+B²)']],
['Circle',['(x−a)²+(y−b)²=r²','Line vs circle: compare the distance d (centre to line) with r. d<r two points · d=r tangent · d>r none.']],
['Conics',['Ellipse x²/a²+y²/b²=1 (a>b>0): c²=a²−b², e=c/a<1, foci (±c,0)','Hyperbola x²/a²−y²/b²=1: c²=a²+b², e=c/a>1, asymptotes y=±(b/a)x','Parabola y²=4px: focus (p,0), directrix x=−p']]],
e:'Circle with centre (1,2), r=3 and line 3x−4y+1=0: d=|3−8+1|/5=4/5<3 ⇒ two intersection points. Ellipse x²/25+y²/9=1: c=4, e=4/5. Parabola y²=8x: focus (2,0).'},
{id:'m-vec',s:'m',t:'Vectors &amp; Complex Numbers',g:[
['Vectors',['Magnitude √(x²+y²)','a·b=x₁x₂+y₁y₂=|a||b|cosθ','Perpendicular ⇔ a·b=0 · parallel ⇔ x₁y₂=x₂y₁']],
['Complex numbers',['i²=−1 · (a+bi)(c+di)=(ac−bd)+(ad+bc)i','Conjugate a−bi · |z|=√(a²+b²)','To divide, multiply top and bottom by the conjugate of the denominator.']]],
e:'a=(2,1) ⟂ b=(x,−4) ⇒ 2x−4=0 ⇒ x=2. And (1+i)/(1−i)=(1+i)²/2=2i/2=i.'},
{id:'m-solid',s:'m',t:'Solid Geometry',g:[
['Volumes &amp; areas',['Prism / cylinder: V=Bh · pyramid / cone: V=⅓Bh','Sphere: V=⁴⁄₃πr³, S=4πr²','Cylinder lateral area 2πrh · cone lateral area πrl (l = slant height)']],
['Coordinates',['Cuboid diagonal √(a²+b²+c²)','3D distance √(Δx²+Δy²+Δz²)']]],
e:'Cube with edge 2: space diagonal = 2√3.'},
{id:'m-prob',s:'m',t:'Probability &amp; Statistics',g:[
['Probability',['P(A)=favourable/total for equally likely outcomes','P(Aᶜ)=1−P(A) · P(A∪B)=P(A)+P(B)−P(A∩B)','nPr=n!/(n−r)! (order matters) · nCr=n!/(r!(n−r)!) (order does not)']],
['Data &amp; normal distribution',['Mean x̄=Σx/n · variance σ²=Σ(x−x̄)²/n · SD σ=√σ²','N(μ,σ²) is a bell curve symmetric about μ: about 68% within μ±σ, 95% within μ±2σ, 99.7% within μ±3σ']]],
e:'5 red + 3 blue cards, draw 2: P(both red)=C(5,2)/C(8,2)=10/28=5/14. Data 2,4,4,4,5,5,7,9: mean 5, variance 4.'},
{id:'p-kin',s:'p',t:'Kinematics &amp; Newton’s Laws',g:[
['Kinematics (constant a)',['v=v₀+at · s=v₀t+½at² · v²=v₀²+2as','Free fall: a=g (use the value given, often 10 or 9.8 m/s²)','On a v–t graph, slope = acceleration and area = displacement']],
['Newton’s laws',['1st: inertia · 2nd: ΣF=ma · 3rd: action–reaction on different bodies','Weight W=mg · friction f=μN']]],
e:'A car starts from rest with a=2 m/s² for 5 s: s=½at²=25 m. A 5 kg box pushed with 30 N against 10 N of friction: a=20/5=4 m/s². Drop from 45 m: t=√(2h/g)=3 s.'},
{id:'p-mom',s:'p',t:'Momentum, Work &amp; Energy',g:[
['Momentum',['p=mv · impulse FΔt=Δp','No external force ⇒ m₁v₁+m₂v₂ = m₁v₁′+m₂v₂′','Stick together: v=(m₁v₁+m₂v₂)/(m₁+m₂)']],
['Work &amp; energy',['W=Fs cosθ · P=W/t=Fv','KE=½mv² · PE=mgh · W_net=ΔKE','Mechanical energy is conserved when only gravity or a spring does work']]],
e:'A 2 kg ball at 3 m/s sticks to a 1 kg ball at rest: v=6/3=2 m/s. A 2 kg block slides from rest down a frictionless slope 1.8 m high: v=√(2gh)=6 m/s (the mass cancels).'},
{id:'p-circ',s:'p',t:'Circular Motion, Gravity, SHM &amp; Waves',g:[
['Circular motion &amp; gravity',['v=ωr · a=v²/r=ω²r · F=mv²/r','F=GMm/r² (distance doubled ⇒ force ÷4) · satellite speed v=√(GM/r)']],
['SHM &amp; waves',['Spring T=2π√(m/k) · pendulum T=2π√(L/g) (small angles) · f=1/T','Wave speed v=fλ']]],
e:'Pendulum length ×4 ⇒ period ×2. A 1000 kg car on a curve of radius 50 m at 10 m/s needs F=mv²/r=2000 N. A wave with f=50 Hz and λ=4 m has v=200 m/s.'},
{id:'p-em',s:'p',t:'Electromagnetism',g:[
['Electrostatics',['Coulomb F=kq₁q₂/r² (k=9×10⁹ N·m²/C²)','E=F/q · point charge E=kQ/r² · V=kQ/r','Uniform field E=U/d · work W=qU']],
['DC circuits',['V=IR · P=IV=I²R=V²/R','Series: same I, R=R₁+R₂','Parallel: same V, 1/R=1/R₁+1/R₂']],
['Magnetism',['Force on a wire F=BIL sinθ · on a moving charge F=qvB sinθ','Circular path radius r=mv/(qB); the magnetic force never changes the speed']],
['Induction',['Φ=BA cosθ · Faraday ε=NΔΦ/Δt · moving rod ε=BLv','Lenz: the induced current opposes the change that causes it']]],
e:'Three 6 Ω resistors in parallel on 12 V: R=2 Ω, I=6 A. A 0.5 m wire with 4 A in a 0.2 T field: F=BIL=0.4 N. A 100-turn coil with flux changing by 0.03 Wb in 0.1 s: ε=30 V.'},
{id:'p-th',s:'p',t:'Thermodynamics',g:[
['Kinetic theory',['A gas is molecules in random motion. Average kinetic energy ∝ absolute temperature T (K=°C+273); pressure comes from collisions with the walls.']],
['Ideal gas',['pV=nRT (R=8.31 J/mol·K) · fixed amount: pV/T=constant','Isothermal pV=const · isobaric V/T=const · isochoric p/T=const. Always use Kelvin.']],
['First law',['ΔU=Q+W (Q = heat absorbed, W = work done ON the gas; an expanding gas has W<0)','Ideal gas at constant temperature: ΔU=0']]],
e:'2 L at 300 K heated at constant pressure to 450 K: V₂=2×450/300=3 L. A gas absorbs 500 J and does 200 J of work: ΔU=500−200=300 J.'},
{id:'p-opt',s:'p',t:'Optics',g:[
['Reflection',['Angle of incidence = angle of reflection (from the normal)','Plane mirror: virtual image, same size, same distance behind the mirror']],
['Refraction',['n=c/v · Snell n₁sinθ₁=n₂sinθ₂','Into a denser medium the ray bends toward the normal','Total internal reflection: dense → rare, angle > critical angle C, sinC=n₂/n₁ (to air: 1/n)']],
['Interference &amp; diffraction',['Young double slit Δx=λL/d','Bright fringe: path difference = mλ · dark fringe: (m+½)λ','Diffraction: waves bend round edges and slits, strongest when slit width ≈ λ']]],
e:'Air → water (n=1.33) at 45°: sin r=0.707/1.33≈0.53 ⇒ r≈32°. Critical angle for n=2 into air: sinC=1/2 ⇒ C=30°. Double slit with λ=600 nm, d=0.3 mm, L=1.5 m: Δx=3 mm.'},
{id:'p-mod',s:'p',t:'Modern Physics',g:[
['Photoelectric effect',['E=hf (h=6.63×10⁻³⁴ J·s) · K_max=hf−W₀ · threshold f₀=W₀/h','Below f₀ no electrons, however bright the light','More intensity = more electrons, not faster ones']],
['Atom (Bohr)',['Eₙ=−13.6 eV/n²','Emitted photon energy hf=E_initial−E_final']],
['Nucleus',['A = protons + neutrons, Z = protons','α decay: A−4, Z−2 · β⁻ decay: Z+1, same A · γ: no change','Half-life: N=N₀(½)^(t/T) · E=mc²']]],
e:'A 5 eV photon on a metal with W₀=2 eV: K_max=3 eV. Hydrogen n=3→2: E=−1.51−(−3.40)=1.89 eV. 80 g with a half-life of 3 days, after 9 days: 10 g.'}
];
var $=function(i){return document.getElementById(i)},done={};
try{done=JSON.parse(localStorage.getItem('csca-done')||'{}')}catch(e){}
function tog(id){done[id]=!done[id];try{localStorage.setItem('csca-done',JSON.stringify(done))}catch(e){}route(1)}
function nav(cur){
var h='',last='',n=0;
L.forEach(function(l){if(l.s!==last){h+='<div class="sh">'+(l.s=='m'?'Math':'Physics')+'</div>';last=l.s}
if(done[l.id])n++;
h+='<a href="#'+l.id+'"'+(l.id==cur?' class="on"':'')+'>'+(done[l.id]?'✓ ':'')+l.t+'</a>'});
$('nav').innerHTML=h;$('prog').textContent=n+' of '+L.length+' lessons done'}
function home(){
document.body.dataset.s='h';
var c=function(s,name,col){return '<div class="card"><h2 style="color:var(--'+col+')">'+name+'</h2>'+L.filter(function(l){return l.s==s}).map(function(l){return '<a href="#'+l.id+'">'+l.t+'</a>'}).join('')+'</div>'};
$('main').innerHTML='<div class="tag">60 MIN · 48 QUESTIONS · 100 POINTS PER SUBJECT</div><h1>CSCA Math &amp; Physics</h1><p>Every lesson has its own page with formulas, tips and worked examples. Pick a lesson, study it, then tick it as done.</p><div class="cards">'+c('m','Math','ma')+c('p','Physics','pa')+'</div><div class="ex"><b>Mock tests</b><p>Four 12-question mock tests with answer keys are in your Study Kit doc. <a href="https://claude.ai/artifact/WS4b3otPypHbG6neHgQkRZ" target="_blank" rel="noopener">Open the Study Kit</a>. Confirm your exam date and rules at csca.cn.</p></div>';
nav('home')}
function route(keep){
var id=location.hash.slice(1),i=L.findIndex(function(l){return l.id==id});
if(i<0){home();return}
var l=L[i],same=L.filter(function(x){return x.s==l.s}),n=same.indexOf(l)+1;
document.body.dataset.s=l.s;
var p=L[i-1],q=L[i+1];
$('main').innerHTML='<div class="tag">'+(l.s=='m'?'MATH':'PHYSICS')+' · LESSON '+n+' OF '+same.length+'</div><h1>'+l.t+'</h1>'+
l.g.map(function(g){return '<h3>'+g[0]+'</h3><ul>'+g[1].map(function(x){return '<li>'+x+'</li>'}).join('')+'</ul>'}).join('')+
'<div class="ex"><b>Worked examples</b><p>'+l.e+'</p></div><div class="bar"><button onclick="tog(\''+l.id+'\')">'+(done[l.id]?'✓ Done (tap to undo)':'Mark as done')+'</button>'+
(p?'<a class="bn" href="#'+p.id+'">← Previous</a>':'')+(q?'<a class="bn" href="#'+q.id+'">Next →</a>':'')+'</div>';
nav(l.id);if(!keep)window.scrollTo(0,0)}
addEventListener('hashchange',function(){route()});route();
</script>
</body>
</html>
