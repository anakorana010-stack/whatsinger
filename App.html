نهايهimport React, { useState, useEffect, useRef } from 'react'
import { supabase } from './supabase'
export default function App() {
const [user, setUser] = useState(null)
const[page, setPage]= useState('login')
const [activeTab, setActiveTab] = useState('chats')
const [email, setEmail] = useState('')
const [password, setPassword] = useState('')
const [messages, setMessages] = useState([])
const [input, setInput] = useState('')
const [isRecording, setIsRecording] = useState(false)
const [soundsEnabled, setSoundsEnabled] = useState(false)
const [sounds, setSounds] = useState({
mic: '', recording: '', typing: '', send: '', open: '', fail: '', success: '',
call_icon: '', video_icon: '', ringtone: '', notif_in: '', notif_out: ''
})
const [unlocked, setUnlocked] = useState(false);
const [pass, setPass] = useState("");
const SECRET = "تخ الملك"; // <-- غيرها لاى كلمة انت عايزها
import CryptoJS from 'crypto-js' // قفل ملكى للرسايل
import React, { useState, useEffect, useRef } from 'react'
import { supabase } from './supabase'
const getZodiac = (dateStr) => {
if(!dateStr) return '';
const d = new Date(dateStr);
const day = d.getDate();
const getZodiac = (day, month) => {
const month = d.getMonth() + 1;

if((month==3 && day>=21) || (month==4 && day<=19)) return 'الحمل ♈';
if((month==4 && day>=20) || (month==5 && day<=20)) return 'الثور ♉';
if((month==5 && day>=21) || (month==6 && day<=20)) return 'الجوزاء ♊';
if((month==6 && day>=21) || (month==7 && day<=22)) return 'السرطان ♋';
if((month==7 && day>=23) || (month==8 && day<=22)) return 'الأسد ♌';
if((month==8 && day>=23) || (month==9 && day<=22)) return 'العذراء ♍';
if((month==9 && day>=23) || (month==10 && day<=22)) return 'الميزان ♎';
if((month==10 && day>=23) || (month==11 && day<=21)) return 'العقرب ♏';
if((month==11 && day>=22) || (month==12 && day<=21)) return 'القوس ♐';
if((month==12 && day>=22) || (month==1 && day<=19)) return 'الجدي ♑';
if((month==1 && day>=20) || (month==2 && day<=18)) return 'الدلو ♒';
return 'الحوت ♓';
};
const [showMetal, setShowMetal] = useState(false)
const [metalMsg, setMetalMsg] = useState('')
const [metalReply, setMetalReply] = useState('')
const messagesEndRef = useRef(null)
let mediaRecorder = null
let audioChunks = []
const ADMIN_ID = '00000000-0000-0000-0000-000000000000'
// 1. حالة الاشتراك الملكي
const [subscription, setSubscription] = useState({
status: 'none', // none | gold | silver
plan: null, // 'weekly' | 'monthly'
startDate: null,
endDate: null
});
// 2. حالة الزهقان والعداد
const [daysLeft, setDaysLeft] = useState(0);
// 3. دالة الدفع
const subscribe = (plan) => {
const days = plan === 'weekly'? 7 : 30;
const price = plan ==='weekly'? 5 : 10;
alert(`جارى الدفع ${price}$... اول 7 ايام مجانا 👑`)
const start = new Date();
const end = new Date();
end.setDate(end.getDate() + days);
setSubscription({status: 'gold', plan: plan, startDate: start, endDate: end})
}
// 4. فحص الانذار والزهقان
useEffect(()=>{
if(subscription.endDate){
const now = new Date();
const diff =subscription.endDate - now;
const days = Math.ceil(diff / (1000*60*60*24));
setDaysLeft(days > 0 ? days : 0);
if(days <= 10 && days > 0 && subscription.status === 'gold'){
setSubscription(prev => ({...prev, status: 'silver'}))
alert('باقى 10 ايام! التاج اصبح فضى 🥈')
}
if(days <= 0 && subscription.status !== 'none'){
setSubscription({status: 'none', plan: null, startDate: null, endDate: null})
alert('انتهت الشارة. التاج اصبح فضى 🥈')
}
}
useEffect(() => {
supabase.auth.getSession().then(({ data: { session } }) => {
if (session) {
setUser(session.user)
setPage('main')
setActiveTab('chats')
}
})
}, [])
// 1- العد التنازلى للشارة الذهبية
const [goldBadgeTimer, setGoldBadgeTimer] = useState(60) // 60 ثانية للشارة
useEffect(() => {
const t = setInterval(() => {
setGoldBadgeTimer(prev => prev > 0 ? prev - 1 : 0)
}, 1000)
return () => clearInterval(t)
}, [])
// 2- عداد المستخدمين
const [onlineUsers, setOnlineUsers] = useState(1)
// 3- حالات العيون
const [eyeState, setEyeState] = useState('closed') // closed, blinking, crying, laughing, sleeping, yawning
const [messageStatus, setMessageStatus] = useState('none') // none, sent, delivered, read
// 4- السبيكة
const [showGoldIngot, setShowGoldIngot] = useState(false)
// الأصوات
const playSound = (type) => {
// هنحط هنا ملفات الصوت بعدين
console.log('صوت:', type)
// مثال: new Audio('/sounds/'+type+'.mp3').play()
}
// لما تبعت رسالة
const sendMessage = () => {
setMessageStatus('sent')
setEyeState('blinking')
playSound('send')
// محاكاة عدم وصول الرسالة
setTimeout(() => {
setMessageStatus('failed')
setEyeState('crying')
playSound('cry')
}, 2000)
}
// لما تعيد الإرسال والرسالة توصل
const resendMessage = () => {
setMessageStatus('delivered')
setEyeState('laughing')
playSound('laugh_wipe')
setTimeout(() => {
setEyeState('blinking')
}, 2000)
}
// لما الرسالة تتفتح
const onMessageRead = () => {
setEyeState('open')
playSound('open_eye')
}
// لو محدش فاتح - العيون تنام
useEffect(() => {
if (messageStatus === 'none' && onlineUsers <= 1) {
const sleepTimer = setTimeout(() => {
setEyeState('yawning')
playSound('yawn')
setTimeout(() => setEyeState('sleeping'), 2000)
}, 10000) // بعد 10 ثواني من غير رسائل تنام
return () => clearTimeout(sleepTimer)
}
}, [messageStatus, onlineUsers])
// سقوط السبيكة
const dropGoldIngot = () => {
setShowGoldIngot(true)
playSound('gold_drop') // صوت رنة الدهب
setTimeout(() => setShowGoldIngot(false), 2000)
}
const loginEmail = email.includes('@') ? email : email + '@whatsinger.com';
try {
const { error } = await supabase.auth.signInWithOtp({ email: loginEmail });
if(error) console.log('supabase غلط، بس هنكمل');
} catch(e) { console.log('دخول اوفلاين'); }
alert(' بعتنا الكود على الجيميل،او ابل او اكتب اي كود هنا عشان التجربة');
setPage('verify');
}
const handleVerify = async (code) => {
const { data, error } = await supabase.auth.verifyOtp({
email: email,
token: code,
type: 'email'
})
if (error) return alert('الكود غلط')
setUser(data.user)
setPage('main')
setActiveTab('chats')
}
const handleLogin = async () => {
if (!email) return alert('اكتب الايميل يا امبراطور')
const { error } = await supabase.auth.signInWithPassword({ email, password })
if (error) return alert(error.message)
setPage('main')
setActiveTab('chats')
}
const handleSignup = async () => {
if (!email || !password) return alert('اكتب الايميل والباسورد')
const { data, error } = await supabase.auth.signUp({ email, password })
if (error) return alert(error.message)
setUser(data.user)
setPage('main')
setActiveTab('chats')
}
// توحيد الدخول - خانة واحدة
const getLoginEmail = () => {
if(!email) return null;
return email.includes('@') ? email : email + '@whatsinger.com';
}
const handleVerify = async (code) => {
if(!code) return alert('اكتب الكود يا امبراطور');
// للتجربة: اى كود بيعدى، و supabase هيفضل موجود
const loginEmail = getLoginEmail();
try {
await supabase.auth.verifyOtp({ email: loginEmail, token: code, type: 'email' });
} catch(e) {}
setUser({ email: loginEmail });
setPage('main');
setActiveTab('chats');
}
const handleLogin = async () => {
if(!email) return alert('اكتب الايميل يا امبراطور يا امبراطور');
const loginEmail = getLoginEmail();
try {
await supabase.auth.signInWithPassword({ email: loginEmail, password: password || '123456' });
} catch(e) {}
setPage('main');
setActiveTab('chats');
}
const handleSignup = async () => {
if(!email || !password) return alert('اكتب الايميل والباسورد');
const loginEmail = getLoginEmail();
try {
const { data } = await supabase.auth.signUp({ email: loginEmail, password });
if(data?.user) setUser(data.user);
} catch(e) {}
setUser({ email: loginEmail });
setPage('main');
setActiveTab('chats');
}
// الدخول بالرقم هو الأساسى - هنزود مش هنغير
const handlePhoneAuth = async () => {
if (!form?.phone || !form?.password) return alert('اكتب رقم الهاتف والباسورد يا امبراطور')
// لو كتب اسمه بس، نكملها احنا
const fakeEmail = form.phone + '@whatsinger.com'
// جرب دخول الأول
let { error } = await supabase.auth.signInWithPassword({ email: fakeEmail, password: form.password })
// لو ملهوش حساب، اعمله حساب جديد بنفس الرقم
if (error) {
const { data, error: signError } = await supabase.auth.signUp({ email: fakeEmail, password: form.password })
if (signError) return alert(signError.message)
setUser(data.user)
}
setPage('main')
setActiveTab('chats')
}
// لو كتب اسمه في الايميل، نكمله احنا
const getEmailFinal = () => {
if (!email) return ''
if (email.includes('@')) return email
return email + '@whatsinger.com'
}
const handleCreate = handlePhoneAuth
const [ isAdmin, setIsAdmin] = useState(false)
const [showCreate, setShowCreate] = useState(false)
const [ messageCount, setMessageCount] = useState(0)
const [ isBored, setIsBored] = useState(false)
const [ appCode, setAppCode] = useState('<h1>مرحبا</h1>')
const [form, setForm] = useState({ 
name: 'راجاف الحسينى', 
password: '', 
phone: '', 
whatsingerEmail: 'rajafelhossine@whatsinger.com', 
gmail: '', 
birthDate: '1987-07-14' 
})
useEffect(()=>{
if(messageCount > 50){
setIsBored(true);
setTimeout(()=>setIsBored(false), 5000);
}
}, [messageCount])
<style>{`@keyframes shake { 0%,100%{transform:translateX(0);} 25%{transform:translateX(-5px);} 75%{transform:translateX(5px);} }`}</style>
@keyframes glow {
0% { text-shadow: 0 0 10px #FFD700; }
50% { text-shadow: 0 0 25px #FFD700, 0 0 40px #FFA500; } 
100% { text-shadow: 0 0 10px #FFD700; }
}
`}</style>
if (!unlocked) return (
<div style={{display:'flex', flexDirection:'column', alignItems:'center', justifyContent:'center', height:'100vh', gap:12}}>
<div style={{textAlign:'center', marginBottom:12, animation:'glow 2s infinite'}}>
<h1 style={{fontSize:36, fontWeight:900, color:'#FFD700', textShadow:'0 0 20px #FFD700'}}>
تـخ 👑
</h1>
</div>
<h2>🔒 قفل الملك "تخ"</h2>
<inpu<div style={{position:'relative', width:'100%'}}>
<input 
type={showPass ? 'text' : 'password'} 
placeholder="اكتب الباسورد ياامبراطور..." 
value={pass} 
onChange={(e)=>setPass(e.target.value)} 
style={{padding:10, fontSize:16, width:'100%', paddingRight:40}}
/>
<button 
onClick={()=> setShowPass(!showPass)}
style={{position:'absolute', right:10, top:'50%', transform:'translateY(-50%)', background:'none', border:'none', cursor:'pointer', fontSize:20}}
>
{showPass ? '👁️' : '🙈'}
</button>
</div>
<button onClick={()=> {
if(pass === SECRET) {
sounds.goldDrop.play(); // صوت الفلوس يا ملك
setUnlocked(true);
else {
alert('غلط يا ملك 😂')
document.body.style.animation = 'shake 0.5s';
setTimeout(()=> document.body.style.animation = '', 500);
}
}} style={{padding:'10px 20px'}}>دخول</button>
export default function App() {
const [user, setUser] = useState(null)
const[currentPage,setCurrentPage] = useState('login')
const [activeTab, setActiveTab] = useState('chats')
const [eyeState, setEyeState] = useState('normal')
const [isBored, setIsBored] = useState(false)
const [lastActivity, setLastActivity] = useState(Date.now())
// العيون بتزهق لو محدش بعت رسالة لمدة 30 ثانية
useEffect(() => {
const timer = setInterval(() => {
if(Date.now() - lastActivity > 30000) setIsBored(true)
else setIsBored(false)
}, 5000)
return () => clearInterval(timer)
}, [lastActivity])
// 1. States جديدة فوق خالص مع باقى الuseState
const [users, setUsers] = useState([]) // كل الناس
const [friendRequests, setFriendRequests] = useState([]) // الطلبات المعلقة
const [showAddFriend, setShowAddFriend] = useState(false) // مودال الاضافة
// 2. دالة تجيب كل اليوزرز ماعدا انت
const loadUsers = async () => {
const { data } = await supabase.from('profiles').select('*').neq('id', user.id)
setUsers(data || [])
}
// 3. دالة تبعت طلب صداقة
const sendFriendRequest = async (targetId) => {
await supabase.from('friend_requests').insert({
from_user: user.id,
to_user: targetId,
status: 'pending'
})
playSound('goldDrop') // ترنجرجر
alert('تم ارسال الطلب يا ملك 👑')
}
// 4. دالة تقبل/ترفض
const acceptRequest = async (reqId, fromId) => {
await supabase.from('friend_requests').update({status: 'accepted'}).eq('id', reqId)
// نضيفهم اصحاب في جدول friends
await supabase.from('friends').insert([{user_id: user.id, friend_id: fromId}, {user_id: fromId, friend_id: user.id}])
playSound('eyeLaugh') // ضحكة
}

// 5. States البروفايل
const [profileUser, setProfileUser] = useState(null) // اليوزر اللي فاتح بروفايله
const [userPosts, setUserPosts] = useState([]) // منشوراته
// 6. دالة تفتح البروفايل
const openProfile = async (userId) => {
const { data: profile } = await supabase.from('profiles').select('*').eq('id', userId).single()
const { data: posts } = await supabase.from('posts').select('*').eq('user_id', userId).order('created_at', {ascending:false})
setProfileUser(profile)
setUserPosts(posts || [])
setCurrentPage('profile') // هنعمل صفحة اسمها profile
playSound('eyeBlink') // بربش
}
// 7. States المجموعات والحماية
const [groups, setGroups] = useState([])
const [keyboardLocked, setKeyboardLocked] = useState(false) // قفل الكيبورد
const [hackerAlert, setHackerAlert] = useState(null) // لو هاكر دخل
// 8. دالة قفل الكيبورد الملكى
const toggleKeyboardLock = () => {
setKeyboardLocked(!keyboardLocked)
playSound('goldDrop')
alert(keyboardLocked ? 'الكيبورد اتفتح 🔓' : 'الكيبورد اتقفل 🔒')
}
// 9. حماية الهاكر - تشتغل تلقائى لو حد بعت كود <script>
const checkForHacker = (text) => {
if(text.includes('<script') || text.includes('hack') || text.includes('virus')){
setHackerAlert('⚠️ هاكر اتحظر تلقائى')
playSound('fail')
// هنا هنبعتلك انت كادمن + نبلغ الشرطة + نحظر اليوزر
// supabase.from('bans').insert({user_id: hackerId, reason: 'محاولة اختراق'})
return true // ممنوع يتبعت
}
// 10. States التعديل والترجمة والالوان والنار
const [editingMsgId, setEditingMsgId] = useState(null) // بنعدل رسالة رقم كام
const [editText, setEditText] = useState('')
const [textColor, setTextColor] = useState('#FFD700') // لون الكلام دهبى
const [bgColor, setBgColor] = useState('#000') // لون الخلفية اسود
const [keyboardColor, setKeyboardColor] = useState('#FFD700') // لون الكيبورد
const [fireText, setFireText] = useState(false) // الكتابة بالنار شغالة ولا لا
// 11. دالة التعديل - مبتختفيش ابدا زي ما طلبت
const startEdit = (msg) => {
setEditingMsgId(msg.id)
setEditText(msg.text)
playSound('typing')
}
const saveEdit = async () => {
await supabase.from('messages').update({text: editText, edited: true}).eq('id', editingMsgId)
setMessages(prev => prev.map(m => m.id === editingMsgId? {...m, text: editText, edited: true} : m))
setEditingMsgId(null)
playSound('goldDrop')
}
// 12. دالة الترجمة مصرى <> مغربى <> انجليزى
const translateMsg = async (text, toLang) => {
// مثال: هتربطها بـ Google Translate API او MyMemory بعدين
// دلوقتى هنعملها فايك عشان نجرب
const map = {'ازيك ياقمر': 'كى داير يا قمر بالمغربى', 'بحبك': 'كنبغيك'}
return map[text] || text + ` [مترجم لـ ${toLang}]`
}
// 13. ستايل الكتابة بالنار
const fireStyle = fireText? {
background: 'linear-gradient(45deg, #ff0000, #ff7300, #ffeb00, #ff0000)',
backgroundSize: '400% 400%',
WebkitBackgroundClip: 'text',
WebkitTextFillColor: 'transparent',
animation: 'glow 2s ease infinite'
} : {}
return false
}
// 14. States سجل حلمك 
const [dreamText, setDreamText] = useState('')
const [dreamVideoUrl, setDreamVideoUrl] = useState(null)
const [generatingDream, setGeneratingDream] = useState(false)
const [dreamPaid, setDreamPaid] = useState(false) // هتبقى true بعد الدفع
// 15. دالة توليد الحلم بـ Luma
const generateDreamVideo = async () => {
if(!dreamPaid){
alert('اشترك الاول يا ملك ب 5$ عشان نفعل Luma 👑')
return
}
setGeneratingDream(true)
playSound('vinyl') // صوت اسطوانة
try{
// انت قايل المفاتيح مربوطة خلاص
const res = await fetch(`${import.meta.env.VITE_SUPABASE_URL}/functions/v1/luma-generate`, {
method: 'POST',
headers: {'Content-Type': 'application/json', 'Authorization': `Bearer ${import.meta.env.VITE_SUPABASE_ANON_KEY}`},
body: JSON.stringify({prompt: dreamText, user_id: user.id})
});
const data = await res.json()
setDreamVideoUrl(data.video_url) // Luma هترجع لينك الفيديو
// نخزن الحلم فى السيرفر حتى لو اتمسح من عنده
await supabase.from('dreams').insert({user_id: user.id, text: dreamText, video_url: data.video_url})
playSound('goldDrop')
} catch(err){
alert('فشل توليد الحلم')
playSound('fail')
}
setGeneratingDream(false)
}
const [email, setEmail] = useState('')
const [password, setPassword] = useState('')
// صفحة انشاء الحساب - فورم الـ 14 خانة
const [form, setForm] = useState({
name: '',
password: '',
phone: '',
whatsingerEmail: '',
gmail: '',
birthDate: '',
job: '',
governorate: '',
center: '',
moved: '',
movedTo: '',
studyType: '',
studyPlace: '',
gender: '',
status: '',
nickname: ''
});
const [zodiac, setZodiac] = useState('');
const handleChange = (key, value) => {
setForm(prev => ({...prev, [key]: value}));
};
// الدخول بالرقم هو الاساسى
const handleCreate = async () => {
if(!form.phone || !form.password) return alert('اكتب رقم الهاتف والباسورد يا امبراطور');
const fakeEmail = form.phone + '@whatsinger.com';
try {
let { error } = await supabase.auth.signInWithPassword({ email: fakeEmail, password: form.password });
if(error) {
const { data, error: signError } = await supabase.auth.signUp({ email: fakeEmail, password: form.password });
if(signError) return alert(signError.message);
if(data?.user) setUser(data.user);
}
} catch(e) {}
setUser({ email: fakeEmail });
setCurrentPage('main');
};
const [messages, setMessages] = useState([])
const [input, setInput] = useState('')
const [badgeStatus, setBadgeStatus] = useState('none')
const [daysLeft, setDaysLeft] = useState(0)
// 1. حالة الاشتراك الملكى
const [subscription, setSubscription] = useState({
status: 'none',
plan: null,
startDate: null,
endDate: null
});
// 3. دالة الدفع
const subscribe = (plan) => {
const days = plan === 'weekly'? 7 : 30;
const price = plan ==='weekly'? 5 : 10;
alert(`جارى الدفع ${price}$... اول 7 ايام مجانا 👑`)
const start = new Date();
const end = new Date();
end.setDate(end.getDate() + days);
setSubscription({status: 'gold', plan: plan, startDate: start, endDate: end})
}
// 4. فحص الانذار - التاج يبقى فضى لما يفضل 10 ايام
useEffect(()=>{
if(subscription.endDate){
const now = new Date();
const diff = subscription.endDate - now;
const days = Math.ceil(diff / (1000*60*60*24));
setDaysLeft(days > 0 ? days : 0);
if(days <= 10 && days > 0 && subscription.status === 'gold'){
setSubscription(prev => ({...prev, status: 'silver'}))
alert('باقى 10 ايام! التاج اصبح فضى 🥈')
}
if(days <= 0 && subscription.status !== 'none'){
setSubscription({status: 'none', plan: null, startDate: null, endDate: null})
alert('انتهت الشارة. التاج اصبح فضى 🥈')
}
}
}, [subscription])
const [isRecording, setIsRecording] = useState(false)
const [showPass,setShowPass] = useState(false);
const [soundsEnabled, setSoundsEnabled] = useState(true)
const [sounds, setSounds] = useState({
goldDrop:new Audio('data:audio/wav;base64,UklGRiIAAABXQVZFZm10IBAAAAABAAIARKwAAESsAAABAAZGF0YQQAAAAA//8AAP//AAD//wAA//8AAP//AAD//wAA'), // ترنجرجر
eyeBlink:new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAIARKwAAESsAAABAAZGF0YQQAAAAA//8AAP//AAD//wAA'), // بربش
eyeCry:new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAIARKwAAESsAAABAAZGF0YQQAAAAA//8AAP//AAD//wAA'), // عياط واح
eyeLaugh:new Audio('data:audio/wav;base64,UklGRiQAAABXQVZFZm10IBAAAAABAAIARKwAAESsAAABAAZGF0YQQAAAAA//8AAP//AAD//wAA'), // ضحكة ه
mic: 'https://cdn.freesound.org/previews/131/131142_2337290-lq.mp3',
vinyl: 'https://cdn.freesound.org/previews/344/344288_5121236-lq.mp3',
goldDrop: 'https://cdn.freesound.org/previews/476/476178_9492730-lq.mp3',
call_icon: 'https://cdn.freesound.org/previews/341/341106_5300988-lq.mp3', // صوت اتصال
video_icon: 'https://cdn.freesound.org/previews/323/323574_4813298-lq.mp3', // صوت فيديو 
ringtone: 'https://cdn.freesound.org/previews/270/270331_5123856-lq.mp3', // رنه الموبايل الملكي
notif_in: 'https://cdn.freesound.org/previews/254/254316_4448315-lq.mp3', // اشعار داخل
notif_out: 'https://cdn.freesound.org/previews/254/254316_4448315-lq.mp3', // اشعار خارج
ringtone: 'https://انسخ_الرابط_بتاعك_هنا.mp3', // رنة التخ الملكى
recording: '', typing: '', send: '', open: '', fail: '', success: '',
call_icon: '', video_icon: '', ringtone: '', notif_in: '', notif_out: ''
});
const [isAdmin, setIsAdmin] = useState(false)
const [appCode, setAppCode] = useState('<h1>مرحبا</h1>')
const updateAppCode = (code) => setAppCode(code)
}
const c = { bg: '#000', card: '#000', main: '#FFD700', text: '#FFD700' }
const [showMetal, setShowMetal] = useState(false)
const [metalMsg, setMetalMsg] = useState('')
const [metalReply, setMetalReply] = useState('')
const messagesEndRef = useRef(null)
let mediaRecorder = null
let audioChunks = []
const ADMIN_ID = 'ضع_هنا_user_id_بتاعك'
useEffect(() => {
supabase.auth.getUser().then(({ data }) => {
setUser(data.user)
if(data.user) {
setCurrentPage('main')
loadUserData(data.user.id)
if(data.user.id === ADMIN_ID) setIsAdmin(true)
}
})
}, [])
const loadUserData = async (id) => {
const { data } = await supabase.from('profiles').select('*').eq('id', id).single()
if(data){
const days = data.days_left || 0
setDaysLeft(days)
// التاج والشارة الذكية "تخ"
if (days <= 0) {
setBadgeStatus('hidden') // خلص = اختفى
} else if (days <= 10) {
setBadgeStatus('silver') // فاضل 10 ايام او اقل = فضة تحذير 
} else {
setBadgeStatus('gold') // شغال = دهبى
}
setSounds(data.sounds || sounds)
}
}
const playSound = (name) => {
if(!soundsEnabled ||!sounds[name]) return
new Audio(sounds[name]).play().catch(()=>{})
}
const askMetal = async () => {
if(!metalMsg.trim()) return
setMetalReply('ميتال بيكتب...')
playSound('typing')
// هنا بتكلم API بتاعى
try {
const res = await fetch(`${import.meta.env.VITE_SUPABASE_URL}/functions/v1/metal`, {
method: 'POST',
headers: {'Content-Type': 'application/json'},
body: JSON.stringify({msg: metalMsg})
});
setMetalReply(data.reply)
playSound('send')
} catch(err) {
setMetalReply('حصل خطأ، جرب تاني')
playSound('fail')
}
// صفحة تسجيل الدخول
if(page==='login' ||!user) return (
<span>{user.name}</span>
{/* التاج بيقلب فضى لو فاضل 10 ايام */}
<span style={{
marginLeft:5, 
fontSize:20, 
color: badgeStatus === 'gold' ? 'gold' : 'silver'
}}>👑</span>
{/* الشارة تختفى لو خلصت، تبقى فضى لو فاضل 10 ايام */}
{badgeStatus !== 'hidden' && 
<span style={{
marginLeft:5, 
fontSize:18, 
color: badgeStatus === 'gold' ? 'gold' : 'silver',
title: badgeStatus === 'silver' ? `فاضل ${daysLeft} ايام` : ''
}}>⭐</span>
}
<div style={{...s.page,background:c.bg}}>
<div style={s.logo}>👑 <span style={{color:c.main}}>Whatsinger</span></div>
<h3 style={{color:c.main, textAlign:'center'}}>انا المالك الرسمى لتطبيق Whatsinger</h3>
<p style={{color:c.main, textAlign:'center'}}>
What Singer= ماذا يغنى + بيغنى ايه + ماذا ارسل<br/>
سجل حلمك او بعتلى ايه بالمصرى
</p>
<input style={s.input} placeholder="ايميلك او رقمك" value={email.phone} onChange={e=>setEmail(e.target.value)} />
<input style={s.input} placeholder="باسووردك" type="password" value={password} onChange={e=>setPassword(e.target.value)} />
// زرار الدخول
<button style={s.btn} onClick={async () => {
if(!email){ alert('اكتب ايميلك يا امبراطور'); return }
try {
const { error } = await supabase.auth.signInWithPassword({email, password});
if(error){ alert('الايميل او الباسورد غلط'); return; }
} catch(e) { console.log('دخول اوفلاين'); }
setUser({email: email});
setPage('main');
setActiveTab('chats');
setIsLoggedIn(true);
}}>دخول</button>
<button style={s.btnOutline} onClick={async () => {
let raw = email.trim();
if(!raw){ alert('اكتب ايميلك او رقم تليفونك يا امبراطور'); return }
if(!password || password.trim().length < 4){ alert('الباسورد لازم 4 حروف او اكتر على الأقل'); return }
let finalEmail = raw;
if(raw.includes('@')){
finalEmail = raw.toLowerCase();
} else {
let cleanPhone = raw.replace(/[\s\-\+]/g, '');
if(cleanPhone.startsWith('20')) cleanPhone = cleanPhone.slice(2);
if(cleanPhone.startsWith('0')) cleanPhone = cleanPhone.slice(1);
finalEmail = cleanPhone + '@phone.com';
}
try {
const { error } = await supabase.auth.signInWithPassword({email: finalEmail, password});
await supabase.auth.signUp({email, password});
} catch(e) {
console.log('حساب اوفلاين');
}
setUser({email: email});
setPage('create');
setIsLoggedIn(true);
<input style={s.input} placeholder="ايميلك او رقمك" value={email} onChange={e=>setEmail(e.target.value)} />
<input style={s.input} placeholder="باسووردك" type="password" value={password} onChange={e=>setPassword(e.target.value)} />
<button style={s.btn} onClick={()=>supabase.auth.signInWithPassword({email,password})}>دخول</button>
<button style={s.btnOutline} onClick={()=>setCurrentPage('create')}>حساب جديد - 7 ايام مجانا</button>
<button style={s.metalBtn} onClick={()=>setShowMetal(true)}>
🤖 ميتال المبرمج الذكي
</button>
<p style={{color:c.main, textAlign:'center', fontSize:12}}>
صنع بواسطة راجاف الحسينى
</p>
</div>
)
// صفحة انشاء الحساب
if(currentPage==='create') return (
<div style={{minHeight:'100vh', background:'#000', color:'#FFD700', display:'flex', flexDirection:'column', alignItems:'center', justifyContent:'center', padding:20}}>
<h1 style={{fontSize:30, fontWeight:'bold', marginBottom:20}}>👑 إنشاء حساب ملكى</h1>
حساب جديد - 7 ايام مجانا
<div style={{width:'100%', maxWidth:350, textAlign:'right'}}>
<span style={s.label}>1- الاسم</span>
<input style={s.input} placeholder="راجاف الحسينى" value={form.name} onChange={e => handleChange('name', e.target.value)} />
<span style={s.label}>2- الرقم السرى</span>
<input style={s.input} type="password" placeholder="الباسورد" value={form.password} onChange={e => handleChange('password', e.target.value)} />
<span style={s.label}>3- رقم الهاتف</span>
<input style={s.input} type="tel" placeholder="01xxxxxxxxx"
value={form.phone} onChange={e => handleChange('phone', e.target.value)} />
<span style={s.label}>4- بريد الحساب (اختيارى - ممكن تعمله بعدين)</span>
<input style={s.input} placeholder="rajafelhossine@whatsinger.com" value={form.whatsingerEmail} onChange={e => handleChange('whatsingerEmail', e.target.value)} />
<span style={s.label}>5- بريد التسجيل جيميل او ابل</span>
<input style={s.input} placeholder="example@gmail.com" value={form.gmail} onChange={e => handleChange('gmail', e.target.value)} />
<span style={s.label}>6- تاريخ الميلاد</span>
<input type="date" onChange={(e)=>{
const d = new Date(e.target.value)
setBirthDate(e.target.value)
setZodiac(getZodiac(d.getDate(), d.getMonth()+1))
}} />
<div style={{color:'#FFD700', textAlign:'center', margin:'10px 0', fontWeight:700}}>برجك: {zodiac}</div>
<span style={s.label}>7- المهنة</span>
<input style={s.input} placeholder="مثال: طالب، مهندس" value={form.job || ''} onChange={e => handleChange('job', e.target.value)} />
<span style={s.label}>8- المحافظة</span>
<input style={s.input} placeholder="مثال: القاهرة" value={form.governorate || ''} onChange={e => handleChange('governorate', e.target.value)} />
<span style={s.label}>9- المركز / الحى </span>
<input style={s.input} placeholder="مثال: مدينة نصر" value={form.center || ''} onChange={e => handleChange('center', e.target.value)} />
<span style={s.label}>10- انتقلت لمكان تانى؟</span>
{(form.moved === 'محافظة' || form.moved === 'دولة أخرى') && (
<input style={s.input} placeholder="لو انتقلت، فين دلوقتى؟" value={form.movedTo || ''} onChange={e => handleChange('movedTo', e.target.value)} />
)}
<select style={s.input} value={form.moved || ''} onChange={e => handleChange('moved', e.target.value)}>
<option value="">اختر</option>
<option value="لا">لا</option>
<option value="محافظة أخرى">محافظة أخرى</option>
<option value="دولة أخرى">دولة أخرى</option>
</select>
<input style={s.input} placeholder="لو انتقلت، فين دلوقتى؟" value={form.movedTo || ''} onChange={e => handleChange('movedTo', e.target.value)} />
<span style={s.label}>11- الدراسة</span>
{(form.studyType === 'مدرسة' || form.studyType === 'جامعة') && (
<input style={s.input} placeholder="اسم المدرسة أو الجامعة" value={form.studyPlace || ''} onChange={e => handleChange('studyPlace', e.target.value)} />
)}
<select style={s.input} value={form.studyType || ''} onChange={e => handleChange('studyType', e.target.value)}>
<option value="">اختر</option>
<option value="مدرسة">مدرسة</option>
<option value="جامعة">جامعة</option>
<option value="خريج">خريج</option>
<option value="لا أدرس">لا أدرس</option>
</select>
<input style={s.input} placeholder="اسم المدرسة أو الجامعة" value={form.studyPlace || ''} onChange={e => handleChange('studyPlace', e.target.value)} />
<span style={s.label}>12- الجنس</span>
<select style={s.input} value={form.gender || ''} onChange={e => handleChange('gender', e.target.value)}>
<option value="">اختر</option>
<option value="ذكر">ذكر</option>
<option value="أنثى">أنثى</option>
</select>
<span style={s.label}>13- الحالة</span>
<select style={s.input} value={form.status || ''} onChange={e => handleChange('status', e.target.value)}>
<option value="">اختر</option>
<option value="أعزب">أعزب</option>
<option value="مرتبط">مرتبط</option>
<option value="متزوج">متزوج</option>
<option value="مطلق">مطلق</option>
<option value="أرمل">أرمل</option>
</select>
<span style={s.label}>14- الكنية / اللقب</span>
<input style={s.input} placeholder="مثال: أبو محمد" value={form.nickname || ''} onChange={e => handleChange('nickname', e.target.value)} />
<button style={s.btnOutline} onClick={()=>setPage('main')}>تخطى - أكمل بعدين</button>
<button style={s.btn} onClick={handleCreate}>إنشاء الحساب وإرسال الرمز 🚀</button>
</div>
</div>
)
}
if (page === 'verify') {
return (
<div style={{minHeight:'100vh', background:'#000', color:'#FFD700', display:'flex', flexDirection:'column', alignItems:'center', justifyContent:'center', padding:20}}>
<h1>تأكيد الرمز 🔐</h1>
<p style={{color:'white', textAlign:'center'}}>بعثنا كود على {form.phone?.slice(0,4)}**** و {form.gmail?.slice(0,3)}****</p>
<input style={{...s.btn, textAlign:'center', fontSize:22, letterSpacing:10, maxWidth:350}} placeholder="0000" value={verifyCode} onChange={e => setVerifyCode(e.target.value)} />
<button style={{...s.btn, maxWidth:350}}>
onClick={()=> {
if(verifyCode.trim() === realCode){}
setPage('main');
setActiveTab('chats');
} else {
setError('الرمز غلط، حاول تاني')
}
}}>تأكيد ودخول الشاتات</button>
<button onClick={()=> setPage('create')} style={{background:'none', border:'none', color:'gold', marginTop:10}}>تعديل البيانات</button>
</div>
)
}
// مودال ميتال المبرمج الذكي
if(showMetal) return (
<div style={s.modal}>
<div style={{...s.modalContent, background:c.bg, borderColor:c.dark}}>
<h3 style={{color:c.main}}>🤖 ميتال المبرمج الذكى</h3>
<p style={{color:'#fff', fontSize:12}}>صنع بواسطة راجاف الحسينى</p>
<textarea
style={{...s.input, height:80}}
placeholder="اسألنى أى حاجة... كتابة، فويس، صورة"
value={metalMsg}
onChange={e=>setMetalMsg(e.target.value)}
/>
<button style={s.btn} onClick={askMetal}>اسأل ميتال</button>
<div style={{...s.card, marginTop:10, maxHeight:200, overflowY:'auto'}}>
<p style={{color:c.main}}>رد ميتال:</p>
<p style={{color:'#fff'}}>{metalReply}</p>
</div>
<div style={{display:'flex', gap:10, marginTop:10}}>
<button style={s.iconBtn} onClick={()=>alert('تسجيل فويس')}>🎤</button>
<button style={s.iconBtn} onClick={()=>alert('رفع صورة')}>🖼️</button>
<button style={s.btnOutline} onClick={()=>setShowMetal(false)}>اغلاق</button>
</div>
</div>
</div>
)
// الصفحة الرئيسية بعد الدخول - سطر 118
if(currentPage==='main'){
const isRoyalQueen = false; // false = رجالى، true =حريمى
return (
<div style={{background:'#0b0f1a', minHeight:'100vh', color:'#fff', paddingBottom:70}}>
<div style={{display:'flex', alignItems:'center', justifyContent:'space-between', padding:'12px 16px', borderBottom:'2px solid #FFD700'}}>
<h2 style={{margin:0, color:'#FFD700', fontSize:22, fontWeight:'bold'}}>👑 Whatsinger</h2>
<div onClick={()=>setCurrentPage('settings')} style={{cursor:'pointer', fontSize:24}}>⚙️</div>
</div>
<div style={{padding:'16px'}}>
<h3 style={{color:'#FFD700'}}>مرحباً يا {isRoyalQueen ? 'ملكة' : 'ملك'} 👑</h3>
<p>القصر الدهبى بتاعك جاهز</p>
</div>
{/* الاعدادات - اوعى تمسح دي سطر 150 */}
<div style={{marginTop:20}}>
<button style={{background:'#ff3b30', color:'#fff', border:'none', padding:'10px 20px', borderRadius:8, cursor:'pointer'}}>خروج</button>
</div>
{/* الشريط السفلى التاج الملكى */}
<div style={isRoyalQueen ? sKing.bottomNavQueen : sKing.bottomNavKing}>
<button style={currentPage==='chats' ? sKing.navActive : sKing.navBtn}>💬 chats</button>
<button style={currentPage==='feed' ? sKing.navActive : sKing.navBtn}>📰 feed</button>
<button style={currentPage==='groups' ? sKing.navActive : sKing.navBtn}>👥 groups</button>
<button style={currentPage==='story' ? sKing.navActive : sKing.navBtn}>📸 story</button>
</div>
</div>
)
}
// ستايلات القصر الملكى - حط ده تحت الـ return على طول
const sKing = {
bottomNavKing: {
position: 'fixed',
bottom: 0,
width: '100%',
display: 'flex',
justifyContent: 'space-around',
background: 'linear-gradient(180deg, #FFD700 0%, #FFA500 100%)',
borderTop: '3px solid #B8860B',
padding: '8px 0',
boxShadow: '0 -4px 20px rgba(255, 215, 0, 0.5)'
},
bottomNavQueen: {
position: 'fixed',
bottom: 0,
width: '100%',
display: 'flex',
justifyContent: 'space-around',
background: 'linear-gradient(180deg, #FFB6C1 0%, #FF69B4 100%)',
borderTop: '3px solid #FF1493',
padding: '8px 0',
boxShadow: '0 -4px 20px rgba(255, 182, 193, 0.5)'
},
navBtn: {
background: 'transparent',
border: 'none',
color: '#8B4513',
fontSize: '12px',
fontWeight: 'bold',
padding: '6px 12px',
borderRadius: '12px',
cursor: 'pointer'
},
navActive: {
background: 'linear-gradient(180deg, #FFF8DC 0%, #FFD700 100%)',
color: '#000',
boxShadow: '0 0 15px rgba(255, 215, 0, 0.8)',
border: '2px solid #B8860B'
}
}
</div>
</div>
) // قفلنا return بتاع settings
// صفحة الخصوصية - بعد ما settings قفلت
if(currentPage==='privacy') return (
<div style={{...s.page, background:c.bg}}>
<div style={s.header}>
<button style={s.iconBtn} onClick={()=>setCurrentPage('settings')}>←</button>
<h2 style={{color:c.main}}>الخصوصية والامان</h2>
</div>
<div style={s.content}
// هنا كود الاكواد بتاعتك سطر 150-156 من الصورة
</div>
</div>
) // قفل privacy كدة مثلاً
📸<br/>الاستورى
</button>
</div>
</div>
)
// صفحة الشات داخل الصفحة الرئيسية
const renderChats = () => (
<
<div style={s.messages}>
<div style={s.dateSep}>الجمعة 1 مايو 2026</div>
{isBored &&
<div style={{color:'gold', textAlign:'center', padding:10}}>
يوووه هو انتو مبتزهقوش 😩 متنامو بقى زهقتونى الله 
</div>
}
{messages.map(m=>(
<div key={m.id} style={s.msgWrap}>
<div style={s.msg}>
<div style={{display:'flex', justifyContent:'space-between', fontSize:12}}>
<span>👑 راجاف الحسينى </span>
<span>باقى {daysLeft} يوم</span>
</div>
{m.type==='text' && <div style={{marginTop:5}}>{m.text}</div>}
{m.type==='audio' && <audio controls src={m.text} style={{width:'100%', marginTop:5}} />}
<div style={{display:'flex', justifyContent:'space-between', alignItems:'center', marginTop:5, fontSize:12}}>
<div style={{display:'flex', alignItems:'center', gap:4}}>
{m.status === 'sending' && <span style={{color:'gray', fontSize:14}}>✓</span>}
{m.status === 'sent' && <span style={{color:'gray', fontSize:14}}>✓✓</span>}
{m.status === 'delivered' && <span style={{color:'#53bdeb', fontSize:14}}>✓✓</span>}
{m.status === 'read' && <span style={{color:'#53bdeb', fontSize:14}}>✓✓</span>}
{eyeState === 'delivered' && <span style={{fontSize:14}}>👀</span>}
{eyeState === 'read' && <span style={{fontSize:14}}>😂</span>}
{eyeState === 'failed' && <span style={{fontSize:14}}>😭</span>}
{isBored && <span>🥱 العيون زهقت ونامت 😴</span>}
<span>{m.time}</span>
</div>
<button style={s.transBtn}>ترجمة لغتى لهجتى قريباً</button>
</div>
<div ref={messagesEndRef} />
</div>
<div style={s.inputBar}>
<div style={{display:'flex', gap:10}}>
<span onClick={()=>alert('رفع ملف')}>📎</span>
<span onClick={()=>alert('كاميرا')}>📷</span>
</div>
<input
style={s.inputChat}
placeholder="اكتب على السبيكة الموثقة..."
value={input}
onChange={e=>setInput(e.target.value)}
onKeyDown={e=>e.key==='Enter'&&sendMsg()}
/>
<button onClick={()=>alert('سجل الحلم')} style={s.iconBtn}>🎬</button>
<button onClick={sendMsg} style={s.sendBtn}>➤</button>
<span 
onMouseDown={startAudioRecord} 
onMouseUp={stopAudioRecord}
onTouchStart={startAudioRecord}
onTouchEnd={stopAudioRecord}
>
🎤
</span>
</div>
</>
)
const sendMsg = () => {
if(!input.trim()) return
setLastActivity(Date.now())
playSound('typing')
setEyeState('sending') // 1. 😐 مغمضة + صح رمادى 1
const msg = {id:Date.now(), text: CryptoJS.AES.encrypt(input, 'royal-key-2026').toString(), type:'text', time:new Date().toLocaleTimeString('ar-EG'), status: 'sending'}
setMessages(prev => [...prev, msg])
setInput('')
setTimeout(()=>{ // 2. 😉 صح رمادى 2
setEyeState('sent')
playSound('goldDrop') // ترنجرجر
}, 300)
supabase.from('messages').insert(msg)
.then(()=>{ 
setEyeState('delivered') // 3. 😉 تبربش + صح ازرق
playSound('eyeBlink') 
// 4. الضحكة 😂 - فايك للتجربة
setTimeout(()=>{
setEyeState('read') 
playSound('eyeLaugh') // "ه"
}, 2000) // بعد 2 ثانيه من التوصيل هتضحك لوحدها
})
.catch(()=>{ 
setEyeState('failed') // 5. 😭 عياط
playSound('eyeCry')
})
}
const  startAudioRecord = غير متزامن  ( ) => {
setIsRecording ( true )
تشغيل الصوت ( 'الميكروفون' )
تشغيل الصوت ( 'التسجيل' )
يحاول  {
const  stream = await navigator.mediaDevices.getUserMedia ( { audio : true } )​​​  
mediaRecorder = new MediaRecorder ( stream )
audioChunks = [ ]
mediaRecorder. ondataavailable = e => audioChunks. دفع ( ه. البيانات )
mediaRecorder.onstop = async ( ) = > { 
const  blob = new Blob ( audioChunks, {  type : 'audio/webm'  } )
const  fileName = ` $ { user.id } - ${ Date.now ( ) } . webm`
playSound ( 'goldDrop' ) ; // بدل النجاح
const  {  data  } = supabase. storage . from ( 'voice-messages' ) . getPublicUrl ( fileName )
setMessages ( prev => [ ...prev, {
id :Date. now ( ) ,
نص : بيانات. عنوان URL العام ،
النوع : 'صوتى' ،
الوقت : تاريخ جديد ( ) . toLocaleTimeString ( 'ar-EG' )
} ] )
playSound ( 'goldDrop' ) ; // بدل النجاح
}
mediaRecorder.start ( )​
}  catch ( e )  {
تنبيه ( 'مش قادر على تسجيل مايك' )
setIsRecording ( false )
}
}
const  stopAudioRecord = ( ) => {
إذا كان ( mediaRecorder && isRecording ) {
MediaRecorder.stop ( )​
setIsRecording ( false )
mediaRecorder.stream.getTracks().forEach(track => track.stop())
}
}
// تعديل return الرئيسي عشان يعرض الشات لما activeTab='chats'
if(page==='main' && activeTab==='chats') return (
<div style={{...s.page, background:c.bg}}>
<div style={s.header}>
<div style={{display:'flex', gap:10, alignItems:'center'}}>
<span className="icon-anim" onClick={()=>playSound('call_icon')}>📞</span>
<span className="icon-anim" onClick={()=>playSound('video_icon')}>🎬</span>
<div style={s.m} onClick={()=>setPage('settings')}>P</div>
</div>
</div>
<div style={{textAlign:'center', flex:1}}>
<div style={{display:'flex', alignItems:'center', justifyContent:'center', gap:5}}>
<span>✓</span><span style={{fontWeight:900}}>راجاف الحسينى </span>
{badgeStatus==='gold' && <span>👑</span>}
</div>
<div style={{fontSize:12}}>سبيكة موثقة متصلة - محفوظة</div>
<div style={{fontSize:11}}>اخر ظهور يوم الجمعة 1 مايو 2026</div>
</div>
<div onClick={()=>setPage('settings')}>⚙️</div>
</div>
{renderChats()}
{renderBottomNav()}
</div>
)
// صفحة الإعدادات
if(page==='settings') return (
<div style={{...s.page, background:c.bg}}>
<div style={s.header}>
<button onClick={()=>setPage('main')} style={s.backBtn}>رجوع</button>
<h2>الإعدادات</h2>
<button onClick={()=>setSoundsEnabled(!soundsEnabled)} style={s.soundToggle}>
{soundsEnabled? '🔊' : '🔇'}
</button>
</div>
<div style={{padding:15, paddingBottom:80}}>
<h3 style={{color:c.main}}>رفع الأصوات</h3>
{Object.keys(sounds).map(key=>(
<div key={key} style={s.soundRow}>
<span style={{color:c.main}}>{key}</span>
<input type="file" accept="audio/*" onChange={(e)=>uploadSound(e, key)} />
{sounds[key] && <span style={{color:'green'}}>✓</span>}
</div>
))}
<h3 style={{color:c.main, marginTop:30}}>الاشتراك في الشارة الذهبية</h3>
<p style={{color:'#fff'}}>شهرى 10$ | اسبوعى 5$ | اول 7 ايام مجانا</p>
<p style={{color:'#fff'}}>حالتك: {subscription.status === 'none' ? 'مفيش اشتراك' : subscription.status === 'gold' ? 'دهبى 👑' : 'فضى 🥈'} | فاضل {daysLeft} يوم</p>
<button style={s.btn} onClick={()=>subscribe('weekly')}>اشتراك اسبوعى 5$</button>
<button style={s.btn} onClick={()=>subscribe('monthly')}>اشتراك شهرى 10$</button>
{isAdmin && (
<button style={s.btn} onClick={()=>{setPage('adminVerify'); loadVerifications()}}>
طلبات التحقق من الجنس
</button>
)}
<button style={s.btn} onClick={()=>setPage('appBuilder')}>
🛠️ منشئ التطبيقات والألعاب
</button>
)}
<button style={{...s.btnOutline, marginTop:20}} onClick={()=>supabase.auth.signOut()}>
تسجيل خروج
</button>
</div>
</div>
)
// صفحة منشئ التطبيقات والألعاب
if(page==='appBuilder') return (
<div style={{...s.page, background:c.bg}}>
<div style={s.header}>
<button onClick={()=>setPage('settings')} style={s.backBtn}>رجوع</button>
<h2 style={{color:c.text}}>منشئ التطبيقات والالعاب</h2>
<button onClick={()=>updateAppCode(appCode)} style={s.backBtn}>تحديث</button>
</div>
<p style={{color:'gold', textAlign:'center', fontWeight:'bold'}}>تطبيق واتسنجر 👑</p>
<div style={{display: 'flex', height: '85vh'}}>
<textarea
value={appCode}
onChange={(e)=>setAppCode(e.target.value)}
style={{width:'50%', background:'#000', color:'#0f0', padding:10}}
placeholder="اكتب كود HTML هنا"
/>
<iframe srcDoc={appCode} style={{width:'50%', background:'white'}} />
</div>
</div>
)
const uploadSound = async (e, soundName) => {
const file = e.target.files[0]
if(!file) return
const fileName = `${soundName}-${Date.now()}.mp3`
const { error } = await supabase.storage.from('sounds').upload(fileName, file)
if(error) { alert('فشل الرفع: '+error.message); return }
const { data: urlData } = supabase.storage.from('sounds').getPublicUrl(fileName)
const newSounds = {...sounds, [soundName]: urlData.publicUrl}
setSounds(newSounds)
await supabase.from('profiles').update({sounds: newSounds}).eq('id', user.id)
playSound(soundName)
}
// صفحة التحقق للأدمن
if(page==='adminVerify' && isAdmin) return (
<div style={{...s.page, background:c.bg}}>
<div style={s.header}>
<button onClick={()=>setPage('settings')} style={s.backBtn}>رجوع</button>
<h2>طلبات التحقق</h2>
</div>
<div style={{padding:15, paddingBottom:80}}>
{pendingVerifications.length===0 && <p style={{color:'#fff'}}>مفيش طلبات معلقة</p>}
{pendingVerifications.map(v=>(
<div key={v.id} style={s.card}>
<div style={{display:'flex', gap:10, alignItems:'center'}}>
<img src={v.profiles.avatar_url} style={{width:50,height:50,borderRadius:'50%'}} />
<div>
<p style={{color:c.main}}>{v.profiles.username}</p>
<p style={{color:'#fff', fontSize:12}}>
{new Date(v.created_at).toLocaleDateString('ar-EG')}
</p>
</div>
</div>
<div style={{display:'flex', gap:10, marginTop:10}}>
<button style={{...s.btn, background:'green', flex:1}}
onClick={()=>submitVerification(v.id,'male','تم المراجعة')}>ذكر</button>
<button style={{...s.btn, background:'pink', flex:1}}
onClick={()=>submitVerification(v.id,'female','تم المراجعة')}>أنثى</button>
</div>
<button style={{...s.btnOutline, marginTop:5, width:'100%'}}
onClick={()=>submitVerification(v.id,'unclear','غير واضح')}>غير واضح</button>
</div>
))}
</div>
</div>
)
const loadVerifications = async () => {
if(!isAdmin) return
const { data } = await supabase.from('verifications')
.select('*, profiles!target_user_id(username, avatar_url)')
.is('result', null)
.order('created_at', {ascending:false})
setPendingVerifications(data || [])
}
const submitVerification = async (id, result, note) => {
await supabase.from('verifications')
.update({result, note})
.eq('id', id)
await supabase.from('notifications').insert({
user_id: id,
message: `تم التحقق بواسطة إدارة Whatsinger: النتيجة ${result==='male'?'ذكر':'أنثى'}`
})
loadVerifications()
}
const renderBottomNav = () => (
<div style={sKing.bottomNavKing}>
<button style={activeTab==='feed'?sKing.navActive:sKing.navBtn} onClick={()=>setActiveTab('feed')}>
🏠<br/>الرئيسية
</button>
<button style={activeTab==='chats'?sKing.navActive:sKing.navBtn} onClick={()=>setActiveTab('chats')}>
💬<br/>الشات
</button>
<button style={activeTab==='groups'?sKing.navActive:sKing.navBtn} onClick={()=>setActiveTab('groups')}>
👥<br/>المجموعات
</button>
<button style={activeTab==='story'?sKing.navActive:sKing.navBtn} onClick={()=>setActiveTab('story')}>
📸<br/>الاستورى
</button>
</div>
)
const s = {
page:{minHeight:'100vh',display:'flex',flexDirection:'column',fontFamily:'Cairo',color:'#FFD700'},
logo:{fontSize:32,fontWeight:900,textAlign:'center',padding:20},
input:{width:'100%',padding:12,margin:'8px 0',background:'#000',border:'2px solid #FFD700',borderRadius:8,color:'#FFD700',outline:'none'},
label:{color:'#FFD700',fontWeight:700,fontSize:14,display:'block',marginTop:10},
btn:{width:'100%',padding:12,background:'#FFD700',border:'none',borderRadius:8,fontWeight:900,cursor:'pointer',margin:'5px 0'},
btnOutline:{width:'100%',padding:12,background:'transparent',border:'2px solid #FFD700',borderRadius:8,color:'#FFD700',cursor:'pointer'},
header:{display:'flex',alignItems:'center',padding:10,color:'#000',borderBottom:'3px solid'},
m:{width:35,height:35,borderRadius:'50%',display:'flex',alignItems:'center',justifyContent:'center',fontWeight:900,color:'#fff'},
msg:{
padding:14,
borderRadius:20,
maxWidth:'85%',
fontWeight:700,
color:'#000',
// دهن السبيكة الدهب الملكى
background:'linear-gradient(135deg, #FFD700 0% 20%, #FFA500 40% 60%, #FFD700 80% 100%)',
border:'3px solid #B8860B',
boxShadow:'0 0 25px rgba(255,215,0,0.8), inset 0 0 15px rgba(255,255,255,0.4)',
textShadow:'0 1px 2px rgba(0,0,0,0.3)',
position:'relative',
overflow:'hidden'
},
inputBar:{position:'fixed',bottom:50,left:0,right:0,display:'flex',alignItems:'center',gap:10,padding:10,borderTop:'3px solid'},
inputChat:{flex:1,padding:10,background:'#2A2A2A',border:'2px solid',borderRadius:20,color:'#FFD700',outline:'none'},
iconBtn:{width:40,height:40,borderRadius:'50%',border:'none',cursor:'pointer'},
send:{width:40,height:40,borderRadius:'50%',border:'none',cursor:'pointer'},
control:{position:'fixed',bottom:95,left:0,right:0,display:'flex',gap:5,padding:10,borderTop:'2px solid'},
ctrlBtn:{flex:1,padding:8,border:'none',borderRadius:8,fontWeight:900,color:'#000'},
warn:{flex:1,padding:8,background:'#FFA500',border:'none',borderRadius:8,fontWeight:900},
footer:{position:'fixed',bottom:0,left:0,right:0,padding:10,textAlign:'center',fontWeight:900,color:'#000'},
modal:{position:'fixed',top:0,left:0,right:0,bottom:0,background:'rgba(0,0,0,0.8)',display:'flex',alignItems:'center',justifyContent:'center',zIndex:1000},
modalContent:{padding:20,borderRadius:12,border:'3px solid',width:'90%',maxWidth:400},
transBtn:{background:'transparent',border:'none',color:'#000',textDecoration:'underline',cursor:'pointer'}
}
}
