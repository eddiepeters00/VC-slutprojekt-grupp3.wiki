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

## Alrik Hue
_Added more spin to the spin-animation_

**CSS**
Added css to .spin-message
```css
    filter: brightness(2);
```

**JS**
On line 60 in script.js
```js
setTimeout(()=> {  messageCards[i].classList.remove('spinMessage')}   ,300);
```

## Martin Bugner
_Added styling on the send-message-button_

**CSS**
```css
#message-btn {
    border: 2px solid #422800;
    border-radius: 30px;
    box-shadow: #422800 4px 4px 0 0;
    color: #422800;
    cursor: pointer;
    display: inline-block;
    font-weight: 600;
    font-size: 18px;
    padding: 0;
    text-align: center;
    text-decoration: none;
    user-select: none;
    -webkit-user-select: none;
    touch-action: manipulation;
    padding-bottom: 1em;
}

    #message-btn:hover {
    background-color: #fff;
  }

  #message-btn:active {
    box-shadow: #422800 2px 2px 0 0;
    transform: translate(2px, 2px);
  }
```