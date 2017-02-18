<!DOCTYPE html>
<html>
    <head>
        <title>The Snake</title>
        
<script src="https://www.gstatic.com/firebasejs/3.6.6/firebase.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/jquery/2.2.4/jquery.min.js"></script>
<script src="https://code.jquery.com/ui/1.10.4/jquery-ui.js"></script>
<link href="https://code.jquery.com/ui/1.10.4/themes/ui-lightness/jquery-ui.css" rel="stylesheet">

<script src="https://rawgit.com/bureyburey/Scoreboard-Module/master/scoreboard.js"></script>

 </head>
<body id='bdy' onload='ol();'>
 <div id='fc'>

   <canvas id='canvas1'></canvas>
    
<input type='button' id='leftb' value='Left' onclick='changedir("left")'></input>
<input type='button' id='upb' value='Up' onclick='changedir("up")'></input>
<input type='button' id='downb' value='Down' onclick='changedir("down")'></input>
<input type='button' id='rightb' value='Right' onclick='changedir("right")'></input>
   
 </div>
 
 <div id='fpsc'>0</div>
 <div id='leng'>Snake's Length 0</div>
 <span id='score'>0</span>

 <div id='pbutton' onclick='playstatef();'>Play</div>
 
  <div id='show_scoreboard' onclick='scoreboard.showScoreBoard();'>Scoreboard</div>
  
 <div id='sets'>
 
 <div id='colordiv'>Snake Color Style</div>
 
 <select id='colorstyle'>
 <option>1 Color</option>
 <option>Random Color When Eating Food</option>
 <option>Random Color Every Move</option>
 <option>Random Color On Click</option>
 <option>Random Color Every Frame</option>
 </select>
 
 <div id='selectcolord'>Snake Color&nbsp&nbsp&nbsp
 <input type='color' id='selectcolor' value='#9910ff'></input>
 </div>
 
 <div id='sstyle'>Snake Style &nbsp&nbsp&nbsp
 <select id='ssstyle'>
 <option>Boxes</option>
 <option>Normal</option>
 <option>Circle</option>
 </select>
 </div>
 
 <input type='button' id='startb' value='Apply' onclick='applysets()'></input>
 
 <span id='fcs'>Food Color Style</br></br>
 <select id='fcsse'>
 <option>Color</option>
 <option>Random Color</option>
 <option>Random Color Every Frame</option>
 <option>Same As The Snake</option>
 </select></br></br>
 Food Color &nbsp<input type='color' id='fce' value='#9010ff'></input>
 </span>
 
 </div>
 
 <button id='hackb' onclick='hacktap();'>Hack</button>
 
 <div id='hackd'>

 <div id='lengthd'>Length: 4</div>
 <input type='range' id="lengthe" onchange='changelength(this.value);' value='4' min='4' max='75'></input>
 
 
 <div id='speedd'>Speed: 250</div>
 <input type='range' id="speede" onchange='changespeed(this.value)' value='250' min='40' max='250'></input>
 
 <input type='button' id='applyhack' value='Apply' onclick='hacktap();'></input>
 
 </div>
 </div>
 <script type='text/javascript'>
 
 function f(id) {return document.getElementById(id);}
 
 //the snake position X&Y
 var sposx =new Array();
 sposx[0] =ptp(0,10);
 
 var sposy =new Array();
 sposy[0] =ptp(1,10);
 
 var sclx=ptp(0,3.8),scly=ptp(1,3.8),r=ptp(2,1),speedx=4.1,speedy=4,score=0,movespeed=250,level=0,dms=250,fsclx=0,fscly=0,playstate=0,fds=10,coloreveryframe=0,fcolor='#fff',cwef,cwed,coc,cem,sshape='box',scoreArr=[],scoreSum=0;
 
 var len=4,sdir='right',lastdir ='right';

 //change the direction
function changedir(dir) {
lastdir=sdir;
switch(dir) {
 case 'right' :
 if(lastdir!='left') {sdir=dir}
 break;
    
 case 'left' :
 if(lastdir!='right') {sdir=dir}
 break;
    
 case 'up' :
 if(lastdir!='down') {sdir=dir}
 break;
    
 case 'down' :
 if(lastdir!='up') {sdir=dir}
 break;
 }
 if(coc) {scolor=rc('rgb',50,255);}
}
 
var c=f('canvas1');c.width=ptp(0,100);c.height=ptp(1,80);
 var cx=c.getContext('2d'),cxy=f('fc').getBoundingClientRect();
 
 //whene loss
 function death() {
 
 for(var i=0;i<scoreArr.length;i++) {
    scoreSum+=scoreArr[i];
 }
 if(scoreSum==score) {scoreboard.submitNewScoreDialog(score);}
 else {alert('cheater, nice try tho.')}
var speedd=f('speedd'),lengthd=f('lengthd'),lengthe=f('lengthe'),speede=f('speede');
 
 playstatef();
    movespeed=dms;
    level=0;
    len = 3;
    sposx.splice(1,sposx.length);
    sposy.splice(1,sposy.length);
    score = 0,scoreArr=[];
    scoreSum=0;
    updatedivvalues();
 }
 
 
 //move the snake//
 var lpx=0,lpy=1;
 function ms() {
 lpx=sposx[1];
 lpy=sposy[1];
 for (var g=len;g>0;g--) {
    sposx[g]=sposx[g-1];
    sposy[g]=sposy[g-1];
 }
 

 //wich direction
    switch (sdir) {
       case 'right' :
       if(sposx[0]<=cxy.right) {
       sposx[0]+=ptp(0,speedx);
       } else {sposx[0]=0;changedir('right')}
       break;
       
       case 'left' :
       if(sposx[0]>=0) {
       sposx[0]-=ptp(0,speedx);
       } else {sposx[0]=cxy.right;changedir('left')}
       break;
       
       case 'up' :
       if(sposy[0]>=0) {
       sposy[0]-=ptp(1,speedy);
       } else {sposy[0]=cxy.bottom;changedir('up')}
       break;
       
       case 'down' :
       if(sposy[0]<=cxy.bottom) {
       sposy[0]+=ptp(1,speedy);
       } else {sposy[0]=0;changedir('down');}
       break;
    }
    
     //check if the snake ate the food
if(((sposx[0]>=xy[0]) && (sposx[0]<=xy[0]+fsclx) && (sposy[0]>=xy[1]) && (sposy[0]<=xy[1]+fscly)) || ((sposx[0]+sclx>=xy[0]) && (sposx[0]+sclx<=xy[0]+fsclx) && (sposy[0]+scly>=xy[1]) && (sposy[0]+scly<=xy[1]+fscly))){
   
      len++;
      food();
      updatedivvalues();
    if(cwef) {scolori();}
    if(cwed) {fcolori();}
 AddScore=fsclx-Math.floor(rn(1,6));
   score+=AddScore;
   scoreArr[scoreArr.length]=AddScore;
   prog();
 }
      
      
//check first box(snake) if crash with the tailes
      for(var t=2;t<=len;t++) {
         if(sposx[0]==sposx[t] && sposy[0]==sposy[t]) {
         death();
         }
       }

   
   if(cem) {scolor=rc('rgb', 30, 255);}
f('score').innerHTML='lvl &nbsp&nbspScore </br>&nbsp'+level+'&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp&nbsp'+Math.round(score);
}


 var fpsc=f('fpsc'),fpss=0,ctin=0;
function update() {

cx.clearRect(0,0,c.width,c.height);
//draw all the avialable boxes(snakes)
for (var i=0;i<=len;i++) {

cx.beginPath();
cx.fillStyle=scolor;
cx.shadowBlur=0;
cshape(sshape, i);
cx.fill();
cx.closePath();
 }
 
 //draw the food
 cx.beginPath();
 cx.fillStyle=fcolor;
 cx.shadowColor=fcolor;
 cx.shadowBlur=rn(5,25);
 cx.fillRect(xy[0],xy[1],fsclx,fscly)
cx.closePath();

 fpss++;
 }

 function clearfpss() {
 fpsc.innerHTML=(fpss*2)+' FPS';
 fpss=0;
 }
 

 
 var scd=f('selectcolor'), q=f('colorstyle'),sstyle=f('ssstyle'),sets=f('sets'),fcsse=f('fcsse'),fce=f('fce'),fci=0;
 function applysets() {

    sets.style.visibility='hidden';
    if(scd.value=='#000000') {scd.value='#ffffff';}
    
    switch(q.value) {
    case '1 Color' :
    cwef=0,cem=0,coc=0;
    clearInterval(ctin);
    scolor=scd.value;
    break;
    case 'Random Color When Eating Food' :
    coc=0,cem=0,cwef=1;
    clearInterval(ctin);
    break;
    case 'Random Color Every Move' :
    cwef=0,coc=0,cem=1;
    clearInterval(ctin);
    break;
    case 'Random Color On Click' :
    cwef=0,cem=0,coc=1;
    clearInterval(ctin);
    break;
    case 'Random Color Every Frame' :
    cwef=0,cem=0,coc=0;
    clearInterval(ctin);
    ctin=setInterval(scolori, fds);
    break;
     default :
     scolori(0);
    }
    
    if(sstyle.value =='Boxes') {
        speedx=4.1;
        speedy=4;
        sshape='box';
    }
    else if(sstyle.value=='Normal'){
       speedx=3.8;
       speedy=3.7;
       sshape='box';
    }
    else {
   speedx=4;
   speedy=3.2;
    sshape='circle';
    }
 
    
    switch(fcsse.value) {
       
       case 'Color' :
       cwed=0,fcsc=0;
       fcolor=fce.value;
       clearInterval(fci);
       break;
       case 'Random Color' :
       cwed=1,fcsc=0;
       fcolori();
       clearInterval(fci);
       break;
       case 'Random Color Every Frame' :
       cwed=0,fcsc=0;
        clearInterval(fci); fci=setInterval(fcolori,fds);
   break;
   case 'Same As The Snake' :
   fcsc=1;
      clearInterval(fci);
      cwed=0; fci=setInterval(fcolori,fds);
   break;
    }
    
    playstate=1;
    msf(movespeed, playstate);
    f('pbutton').innerHTML='Stop';
    setTimeout(resize,5000);

 }

//play&stop the game
function playstatef(w) {
var sets=f('sets'),pbutton=f('pbutton');

   if(playstate==1) {
      playstate=0;
      msf(movespeed, playstate);
if(w==0 || w==undefined) {
      sets.style.visibility='visible';
      }
       pbutton.innerHTML='Play';
   }

}

function changelength(v) {
 len=v;
 updatedivvalues();
 sposx.splice(v,sposx.length);
 sposy.splice(v,sposy.length);
}

var hts=1,hackd=f('hackd');
function hacktap() {
    
 playstatef(1);
 if(hts) {
   hackd.style.visibility='hidden';
   hts=0;
   playstate=1;
   msf(movespeed, playstate);
   f('pbutton').innerHTML='Stop';
 }
 else {
   hackd.style.visibility='visible';
   hts=1;
   playstate=0;
   msf(movespeed, playstate);
   f('pbutton').innerHTML='Play';
 }
}

function updatedivvalues() {
    
   speedd.innerHTML='Speed: '+movespeed;
  f('lengthd').innerHTML='Length: '+len;
  f('leng').innerHTML='Length </br>'+len;

  lengthe.value=len;
  speede.value=movespeed;
    
}


var fcs=f('fc').style,cs=c.style
function resize() {
  
fcs.width='100%';
fcs.height='100%';
cs.width=ptp(0,100);
cs.height=ptp(1,80);
c.width=ptp(0,100);
c.height=ptp(1,80);
cx.fillStyle='#91f';
cs.backgroundColor='black';
}

 </script>
 
  <script>
    
 var config = {
    apiKey: "AIzaSyDsnZ4Kmgx7X8byXQVubqmZhA_F-b_Cqgw",
    authDomain: "the-snake-9d17e.firebaseapp.com",
    databaseURL: "https://the-snake-9d17e.firebaseio.com",
    storageBucket: "the-snake-9d17e.appspot.com",
    messagingSenderId: "211094563987"
  };
  firebase.initializeApp(config);
    
    </script>
    
</body>
</html>