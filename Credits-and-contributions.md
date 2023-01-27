# Credits
### Sorayya Ahmadi
_Implemented a progressbar with html and css_

**HTML**
```html
<div class="progress" id="progress-bar">
        <div class="color"></div>
</div>
```

**CSS**
```css
.progress {
    margin: 2rem;
    height: 1rem;
    width: 50%;
    border: 10px solid #0f0905;
    border-radius: 15px;
}

.progress .color {
    background-color: #890404;
    width: 0px;
    height: 10px;
    border-radius: 15px;
    animation: progres 1s linear;
}

@keyframes progres {
    0% {
        width: 0%;
    }

    25% {
        width: 50%;
    }

    50% {
        width: 75%;
    }

    75% {
        width: 85%;
    }

    100% {
        width: 100%;
    }
}
```

### Elias Khayyati
_Implemented a sound-feature when the user clicks on the send-button_

**JS**
```js
const audio = new Audio("https://www.fesliyanstudios.com/play-mp3/779");
audio.play();
```

### Felix Wong
_Implemented a search-feature to search for words in previus messages, counts the amount of returned messages._

**HTML**
```html
div class="search-box">
     <input type="text" id="search-input">
     <button id="search-btn">Search</button>
     <label id="search-result-count"></label>
     <p class="search-error-text"></p>
</div>
<div id="search-results-container"></div>
```

**JS**
```js
//Search functions, display in a container and show the total hits of matching word
onValue(ref(db, '/'), (snapshot) => {
    const searchInput = document.querySelector('#search-input');
    const searchBtn = document.querySelector('#search-btn');
    const searchErrorText = document.querySelector('.search-error-text');
    const searchResultsContainer = document.querySelector('#search-results-container');
    const searchResultCount = document.querySelector('#search-result-count');

    searchBtn.addEventListener('click', searchMessages);

    function searchMessages() {
        const searchQuery = searchInput.value.toLowerCase();
        if (searchInput.value <= 0) {
            searchResultsContainer.innerHTML = '';
            searchResultCount.innerText = ``;
            searchErrorText.innerText = 'No inputs';
        }
        else {
            const filteredMessages = [];
            snapshot.forEach(childSnapshot => {
                if (childSnapshot.val().message.toLowerCase().includes(searchQuery.toLowerCase()))
                    filteredMessages.push(childSnapshot);
            });

            searchResultsContainer.innerHTML = '';

            filteredMessages.forEach(function (childSnapshot) {
                const childData = childSnapshot.val();
                const messageDiv = document.createElement('div');
                messageDiv.innerText = childData.name + ": " + childData.message;
                messageDiv.style.backgroundColor = childData.color;
                messageDiv.classList.add("messageCard");
                searchResultsContainer.appendChild(messageDiv);
            });

            searchResultCount.innerText = `${filteredMessages.length} matching results`;
            searchInput.value = '';
            searchErrorText.innerText = '';
        }
    }
});
```

### Oscar Lundin
_Implemented an garfield-animation. Garfield-animation appears when a message with the text "garfield" is sent._

**HTML**
```html
    <img src="images/garfAppear.png" alt="hot garf" id="garf">
```

**CSS**
```css
#garf {
    display: none;
    height: 150px;
    position: absolute;
    top: 40px; left: 40px;
  }
```

**JS**
```js
let garfAnimation = anime({
    targets: '#garf',
    delay: 200,
    keyframes: [
      {translateY: '24'},
      {translateX: '-45'},
      {rotate: '75'},
      {translateY: '1000'},
      {opacity: 0},
    ],
    autoplay: false,
    })
    
function garfAppear() {
    if (document.getElementById('message-input').value.indexOf("garfield") > -1) {
          console.log('garfield') 
          let garfield = document.getElementById('garf')
          garfield.style.display= "block"
          garfAnimation.play();     
        }else{
          document.getElementById('garf').style.display = "none"
        }
}
```
### MGritt
_Implemented a spin-feature. When a message-card is clicked, the card spins 360deg._

**CSS**
```css
.spinMessage {
    transform: rotate(360deg);
    transition: 300ms ease all;
}
```

**JS**
```js
for (let i = 0; i < messageCards.length; i++) {
    messageCards[i].addEventListener('click', function(){
        console.log('adding');
        messageCards[i].classList.add('spinMessage');
    })
}
```

### Ali Khan
_Implemented a header with an about us page and a footer with social media._

**HTML**
```html
 <!-- HEADER NAVBAR -->
    <nav class="navbar">
        <a class="navbar-link" href="/index.html"><img src="/Nav/Navbar/logo.svg" /></a>
        <div class="navbar-items">
            <ul class="link-list">
                <li class="link-item"><a href="index.html">Home</a></li>
                <li class="link-item"><a href="/Nav/Navbar/about/about.html">About Us</a></li>
            </ul>

            <div class="profilbild">
                <img src="./images/profile/001.png" alt="">
            </div>
        </div>
        <div class="toggle-icon">
            <img class="open-icon show" src="./images/icons/hamburger-icon.png" alt="hamburger">
            <img class="close-icon" src="./images/icons/close-icon.png" alt="close">
        </div>
    </nav>

 <!-- FOOTER --------->
        <footer>
            <ul class="social-icon">
                <li>
                    <a href="">
                        <ion-icon name="call-outline"></ion-icon>
                    </a>
                </li>
                <li>
                    <a href="mailto:....@hotmail.com">
                        <ion-icon name="mail-outline"></ion-icon>
                    </a>
                </li>
                <li>
                    <a href="https://instagram.com">
                        <ion-icon name="logo-instagram"></ion-icon>
                    </a>
                </li>
                <li>
                    <a href="https://www.facebook.com">
                        <ion-icon name="logo-facebook"></ion-icon>
                    </a>
                </li>
                <li>
                    <a
                        href="https://www.google.com/maps/place/Ledebursgatan+5,+211+55+Malmö/@55.5988015,13.0106389,17z/data=!3m1!4b1!4m5!3m4!1s0x4653a159275308af:0xcf60c88a3243e1e2!8m2!3d55.5988015!4d13.0106389">
                        <ion-icon name="location-outline"></ion-icon>
                    </a>
                </li>
            </ul>
            <div class="copyright">
                <p>© 2023 YC. All rights reserved</p>
            </div>
        </footer>
        </div>
        </div>
```


**CSS**
```css
@import url('https://fonts.googleapis.com/css2?family=Poppins:wght@400;500;700&display=swap');


body {
    background-color: #F5F6FA;
}





/* //NAVBARR______________ */
.toggle-icon {
    display: none;
}

.navbar {
    display: flex;
    align-items: center;
    padding: 1rem 3rem;
    background: #fff;
}

.navbar-link {
    width: 105px;
}


.navbar-items {
    width: 100%;
    display: flex;
}

.navbar .link-list {
    display: flex;
    gap: 3rem;
    text-transform: uppercase;
    margin: auto !important;
}

.link-list .link-item.active a {
    color: #007AFF;
}

.link-list .link-item a:hover {
    color: #007AFF;
}

.link-list .link-item a {
    transition: .3s all;
    font-weight: 450;
    font-size: 1.2rem;
    font-family: poppins;
    color: #3E3E81;
}

/* ABOUT */

.wrapper {
    height: 45vh;
    width: 100%;
    background-image: url(../../images/backgrounds/bg2.jpg);
    background-repeat: no-repeat;
    background-position: center;
    background-size: cover;
    justify-content: center;
}

.about-del-top {
    display: flex;
    justify-content: center;
    justify-items: center;
    margin: 2rem 0;
}

.about-del {
    position: relative;
    display: flex;
    justify-content: center;
    justify-items: center;
    margin: 1.875rem;
    gap: 1rem;
}

.about-del-top img {
    width: 30rem;
    border-radius: 10px;

}

h1 {
    color: #3E3E81;
    font-size: 1.8rem;
    padding-right: 2rem;
    margin-top: 4rem;
    text-align: center;
}
/* NAvbar and about  */

    .about-del-top img {
        width: 70%;
    }

    .about-del {
        flex-direction: column;
    }

    footer {
        flex-direction: column;
        padding: 4rem 0;
    }
}






/* footer --------------- */

footer {
    width: 100%;
    background: linear-gradient(blue, skyblue);
    padding: 1rem;
    margin: auto;
    display: flex;
    justify-content: center;
    justify-items: center;
    height: 5rem;
}

footer .social-icon {
    position: relative;
    display: flex;
    justify-content: center;
    align-items: center;
    margin: 10px 0;
    flex-wrap: wrap;
}

footer .social-icon li {
    list-style: none;
}

footer .social-icon li a {
    font-size: 2rem;
    color: #f6f6f6;
    margin: 0 0.625rem;
    display: inline-block;
    transition: 0, 5s;
}

footer .social-icon li a:hover {
    transform: translateY(-0.625);
    color: rgb(192, 12, 12);
}

.copyright {
    display: flex;
    text-align: center;
    align-items: center;
}

footer p {
    font-size: .7rem;
    font-weight: 500;
    line-height: 1.5rem;
    margin: auto;
}
```