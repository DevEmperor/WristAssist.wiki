### Welcome to this brief introduction to WristAssist. Here I will explain how to create an API key to use the app and what other features the app offers.<br>Let's go! :partying_face:

<br>

## How to get an API key :key: 
_API Key? What is it?_ :thinking: 

Well, the app uses OpenAI's ChatGPT interface in the background to achieve the same experience as the original. In order to use this service, every user has to create a so-called "API key" on OpenAI's website and enter it in WristAssist's settings.

When creating this key, you will need to provide a credit / debit card, as each chat with WristAssist costs a small amount. Don't worry: the amounts are so small that even with active use, I don't exceed 0.1 € per month, which has never been debited to me, because the amount is too small. So in reality, **your card will NOT be charged.** :money_mouth_face: 

Now I'll show you how to create your own API key in **5 minutes** so that you can use the app immediately afterwards. :raised_hands: 

1. Go to the [OpenAI website :earth_africa:](https://platform.openai.com/) and create an account (if you don't already have one).
   <details>
     <summary><i>View screenshot</i></summary><br>
     <img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/01.png" alt="screenshot">
   </details>
2. Go to the [billing page :dollar:](https://platform.openai.com/account/billing/overview) and click on "Set up paid account".
   <details>
     <summary><i>View screenshot</i></summary><br>
     <img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/02.png" alt="screenshot">
   </details>
3. Enter your card details (Again, the card will only be charged a few cents per month depending on your usage. You can check your usage at any time [here :chart_with_upwards_trend:](https://platform.openai.com/account/usage))
   <details>
     <summary><i>View screenshot</i></summary><br>
     <img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/03.png" alt="screenshot">
   </details>
4. Now go to the [API keys page :key:](https://platform.openai.com/account/api-keys) and click on "Create new secret key".
   <details>
     <summary><i>View screenshot</i></summary><br>
     <img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/04.png" alt="screenshot">
   </details>
5. After giving the key a name (such as "WristAssist"), you have successfully created the key. It starts with "sk-..." and is now displayed to you.<br>To enter this key into the app, click on the QR code on the watch. Now the fun part begins: you have to enter the entire key on the ticklish little keyboard that is going to appear. :unamused: I know it's annoying, but don't worry: after you've confirmed the key, the app is set up. :partying_face:
<br>(You can always change the API key if you click on "Settings" and "Change API key".)
   <details>
     <summary><i>View screenshots</i></summary><br>
     <table>
       <tr>
          <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/05.png" alt="screenshot"></th>
          <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/06.png" alt="screenshot"></th>
       </tr>
     </table>
   </details>

_**For advanced users:** You can visit [this community project](https://github.com/PawanOsman/ChatGPT#use-our-hosted-api-reverse-proxy) and get **a free API key** to this API proxy. If you choose this option, you will have to change the API host in the settings._

<br>

## How to use WristAssist and all its cool features :star_struck:
**WristAssist is self-explanatory, the app is user-friendly and clearly designed. However, there are some (sometimes rather hidden) functions that I would like to briefly show you here at the beginning:**

### Starting a chat with the AI :brain: 
Click on "New chat" and enter a prompt to start a new chat with the AI. After the AI has replied, you can send your response with the keyboard icon and continue the conversation.<br>
<details>
  <summary><i>View screenshots</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/07.png" alt="screenshot"></th>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/08.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### Save chats for later use :floppy_disk:
A "Save" icon appears at the end of each chat to save the chat for later. Click on it and enter a title so that the chat history (and any future changes) is saved under the menu item "Saved chats".<br>
<details>
  <summary><i>View screenshots</i></summary><br>
    <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/09.png" alt="screenshot"></th>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/10.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### Edit saved chat :pencil2:
Click and hold on the title of a saved chat to see information about token usage, date modified and the option to rename and delete.<br>
<details>
  <summary><i>View screenshot</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/11.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### Reset saved chat :arrows_counterclockwise: 
In each saved chat you will find a "Reset" button at the bottom to reset the chat to the first prompt. This is useful for long chats where only the first prompt is important (e.g. a translator chat).<br>
<details>
  <summary><i>View screenshot</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/12.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### Set a system role for the AI :robot: 
When you press and hold "New chat", you have to enter two prompts: The first is for the system role of the AI in this chat, the second is the usual prompt. With the system role, the AI knows how to behave in general in this chat.<br>
<details>
  <summary><i>View screenshot</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/17.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### Text-to-speech :ear: 
If you click on a message in the chat, it will be spoken out loud by an artificial voice. This means you don't have to read the small text when you're on the move with headphones if you want to read a longer reply.<br>

### Settings :gear: 
In the settings, you can set the API key or change some settings for the AI, the behaviour in the chat and the Text-to-speech function.<br>
<details>
  <summary><i>View screenshots</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/13.png" alt="screenshot"></th>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/14.png" alt="screenshot"></th>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/15.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

### About page :information_source: 
On the About page you will find the total token consumption, which you can reset with a long click.<br>
<details>
  <summary><i>View screenshot</i></summary><br>
  <table>
    <tr>
      <th><img src="https://raw.githubusercontent.com/DevEmperor/WristAssist/master/img/wiki/16.png" alt="screenshot"></th>
    </tr>
  </table>
</details>

**I hope you enjoyed this short introduction and that you will have a lot of fun with WristAssist. If you have any further questions or suggestions, please contact me [via email](mailto:contact@devemperor.net) or [open an issue on GitHub](https://github.com/DevEmperor/WristAssist/issues/new). See you soon! :wave:**