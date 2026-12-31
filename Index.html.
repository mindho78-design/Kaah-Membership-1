<!DOCTYPE html>
<html lang="so">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>KAAH Puntland Membership</title>
<script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
<style>
*{box-sizing:border-box}
body{margin:0;background:#f7f7f7;color:#222;font-family:Arial,sans-serif}
header{background:#f2c230;text-align:center;padding:30px 12px}
header h1{margin:0;font-size:29px}
main{max-width:480px;margin:25px auto;padding:20px;background:white;border-radius:12px}
h2{text-align:center}
input,select{width:100%;padding:13px;margin:8px 0;border:1px solid #ccc;border-radius:7px;font-size:16px}
button{width:100%;padding:14px;margin:8px 0;background:#f2c230;border:0;border-radius:8px;font-size:16px;font-weight:bold}
.note{text-align:center;color:#555;font-size:14px}
#memberForm{display:none}
#message{padding:10px;text-align:center;white-space:pre-wrap}
footer{text-align:center;padding:20px;color:#777}
</style>
</head>
<body>
<header>
<h1>KAAH PUNTLAND</h1>
<p>Diiwaangelinta Xubnaha</p>
<p>Membership Registration</p>
</header>

<main>
<h2>Ku soo dhawoow</h2>
<p class="note">KAAH Puntland Membership System</p>

<section id="accountForm">
<h3>Samee Akoon / Create Account</h3>
<input id="email" type="email" placeholder="Email address" required>
<input id="password" type="password" placeholder="Password" required>
<button onclick="signup()">Isdiiwaangeli / Register</button>
<hr>
<h3>Gal Akoonka / Login</h3>
<button onclick="login()">Login</button>
</section>

<section id="memberForm">
<h3>Foomka Xubinnimada / Membership Form</h3>
<input id="full_name" placeholder="Magaca oo buuxa / Full Name">
<input id="mother_name" placeholder="Magaca hooyada / Mother's Name">
<input id="phone" type="tel" placeholder="Lambarka telefoonka / Phone">
<select id="region">
<option value="">Dooro Gobolka / Select Region</option>
</select>
<input id="district" placeholder="Degmada / District">
<input id="locality" placeholder="Deegaanka / Locality">
<label>Sawirka xubinta / Member Photo</label>
<input id="photo" type="file" accept="image/*">
<button onclick="submitApplication()">Gudbi Codsiga / Submit</button>
<button onclick="logout()">Ka bax / Logout</button>
</section>

<div id="message"></div>
</main>

<footer>KAAH Puntland Membership System</footer>

<script>
const SUPABASE_URL = "https://cfagnolqwuonvysaqqqz.supabase.co";
const SUPABASE_KEY = "sb_publishable_xfNcEAwqUK6vaPpZBywzog_CQhyHvMo";

const db = window.supabase.createClient(SUPABASE_URL,SUPABASE_KEY);
let currentUser = null;

function message(t){
 document.getElementById("message").textContent=t;
}

async function signup(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 if(!email || password.length<6){
  message("Geli email sax ah iyo password ugu yaraan 6 xaraf.");
  return;
 }
 const {error}=await db.auth.signUp({email,password});
 if(error){message(error.message);return;}
 message("Akoonka waa la sameeyey. Fadlan xaqiiji email-kaaga, kadib Login samee.");
}

async function login(){
 const email=document.getElementById("email").value.trim();
 const password=document.getElementById("password").value;
 const {data,error}=await db.auth.signInWithPassword({email,password});
 if(error){message(error.message);return;}
 currentUser=data.user;
 document.getElementById("accountForm").style.display="none";
 document.getElementById("memberForm").style.display="block";
 message("Waad soo gashay. Buuxi xogta xubinnimada.");
 await loadRegions();
}

async function loadRegions(){
 const select=document.getElementById("region");
 const {data,error}=await db.from("kaah_regions").select("*");
 if(error){message("Gobollada lama soo qaadi karin: "+error.message);return;}
 select.innerHTML='<option value="">Dooro Gobolka / Select Region</option>';
 (data||[]).forEach(r=>{
  const id=r.id;
  const name=r.name || r.region_name || r.region || r.title;
  if(id && name){
   const option=document.createElement("option");
   option.value=id;
   option.textContent=name;
   select.appendChild(option);
  }
 });
}

async function submitApplication(){
 const full_name=document.getElementById("full_name").value.trim();
 const mother_name=document.getElementById("mother_name").value.trim();
 const phone=document.getElementById("phone").value.trim();
 const region_id=document.getElementById("region").value;
 const district=document.getElementById("district").value.trim();
 const locality=document.getElementById("locality").value.trim();
 const file=document.getElementById("photo").files[0];

 if(!full_name||!mother_name||!phone||!region_id||!district||!locality||!file){
  message("Fadlan buuxi dhammaan meelaha oo dooro sawirkaaga.");
  return;
 }
 if(!file.type.startsWith("image/")){
  message("Fadlan dooro sawir sax ah.");
  return;
 }
 if(file.size>5*1024*1024){
  message("Sawirku waa inuu ka yaraadaa 5 MB.");
  return;
 }

 message("Codsigaaga waa la gudbinayaa...");

 const path=currentUser.id+"/"+Date.now()+"_"+file.name.replace(/[^a-zA-Z0-9._-]/g,"_");
 const {error:uploadError}=await db.storage.from("member-photos").upload(path,file);
 if(uploadError){message("Sawirka lama kaydin: "+uploadError.message);return;}

 const {data:photoData}=db.storage.from("member-photos").getPublicUrl(path);

 const {error}=await db.from("kaah_membership_applications").insert({
  application_no:"KAAH-"+Date.now(),
  full_name,
  mother_name,
  phone,
  region_id,
  district,
  locality,
  status:"pending"
 });

 if(error){
  message("Codsiga lama kaydin: "+error.message);
  return;
 }
 message("Hambalyo! Codsigaaga waa la gudbiyey. Wuxuu sugayaa ansixinta maamulka.");
}

async function logout(){
 await db.auth.signOut();
 currentUser=null;
 document.getElementById("memberForm").style.display="none";
 document.getElementById("accountForm").style.display="block";
 message("Waad ka baxday akoonka.");
}
</script>
</body>
</html>
