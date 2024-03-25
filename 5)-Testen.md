# Can I Use

## HTML

### ✅ <a onmouseover="alert(document.cookie)">xxs link</a>
<a onmouseover=alert(document.cookie)>xxs link</a>

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/3ccb3675-86a0-42da-ab50-5dcfc6ae62ab)

Goed ondersteund, geen fallback plan nodig

### ✅ formaction

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/2e333985-c378-4c6d-b682-174883dc0964)

Goed ondersteund, geen fallback plan nodig

### ⚠️ preconnect

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/0da0777c-c64f-483a-9b1d-198cd96b0493)

Over het algemeen goed ondersteund, maar kan een fallback implementeren met `dns-prefetch`. Dit doet ongeveer hetzelfde (maar dan iets minder goed), en is beter ondersteund. Dit ziet er in mijn code zo uit:

```html
    <link rel="preconnect" href="https://fonts.googleapis.com" />
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
    <!-- Fallback met dns-prefetch, voor als preconnect niet ondersteund wordt -->
    <link rel="dns-prefetch" href="https://fonts.googleapis.com" />
    <link rel="dns-prefetch" href="https://fonts.gstatic.com" crossorigin />
```

### ✳️ crossorigin

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/21e4a76b-6611-4f46-850c-024b17b810be)

Goed ondersteund, geen fallback plan nodig. Als het niet ondersteund wordt, kan het zijn dat het preconnect attribuut genegeerd wordt. Dit zorgt voor een laadtijd die hooguit 100-500ms langer is. Jammer, maar acceptabel.

## CSS

### flexbox

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/0e9c52c7-a0f2-4720-a1fc-7e676fbcbe5b)

Goed ondersteund, geen fallback plan nodig

### justify-content

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/fe298c80-dd1b-4da6-80d4-c83988462827)

Goed ondersteund, geen fallback plan nodig

### flex-shrink

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/04bedadb-bd52-4362-a076-93695137f7cc)

Goed ondersteund, geen fallback plan nodig

### height: auto

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/f7998da5-ebc5-4c84-b079-b293a0467fa2)

Goed ondersteund, geen fallback plan nodig

### :root

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/b97ff659-7f57-46ba-9b8e-62defcda1d6a)

Goed ondersteund, geen fallback plan nodig

### flex-wrap

![image](https://github.com/Robin1224/the-web-is-for-everyone-interactive-functionality-2024/assets/81151231/6a295b66-9b4c-4d23-be29-3ab1350f2eec)

Goed ondersteund, geen fallback plan nodig
