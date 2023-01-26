# Credits

## OG-gang
### Eddie Peters
### Anna Sundberg
### Louise Kanizsai Ståhl
### Signe Lindström


## Contributions from other groups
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



