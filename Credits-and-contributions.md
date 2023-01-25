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

