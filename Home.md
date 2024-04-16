## Welcome to the zukiJS Wiki!

The `zukiJS` module is the Javascript adaptation of the [`zukiPY`](https://github.com/Launchers-1/zukiPy) Python module which is designed to interact with the [ZukiJourney](https://zukijourney.xyzbot.net/) API for chat and image interactions using various AI models (including a Free GPT-4, Claude, Mistral, and more...).
To use these models, as well as gain access to the api, please visit [our Discord server](https://discord.gg/zukijourney) and claim your API key.
```js
import { ZukiCall } from "./Modules/ZukiCall.js";
/**
 * You only need to import the ZukiCall class to access the rest of the wrapper. 
 * If JavaScript can't find the folder, make sure you have a package.json file
 * in the same directory level and has this written in it:
 * { "type": "module" } 
 */

const API_KEY = ""; //As usual, set this value to your API key.
const API_BACKUP_KEY = ""; //Set this value to your backup API key, if you have one (optional).

//The ZukiCall class handles sending and receiving messages to our LLM with the API.

let zukiAI = new ZukiCall(API_KEY, API_BACKUP_KEY, "gpt-3.5")
```
### Initialization
* **Parameters:**
* `API_KEY` (str): The API key for the ZukiJourney API.
* `API_BACKUP_KEY` (str, optional): A backup API key, default is an empty string.
* `model` (str, optional): The AI model to use for chat interactions. Default is `"gpt-3.5"`.
* `systemPrompt` (str, optional): A system prompt to guide the AI's responses. Default is `""`.
* `temperature` (str, optional): A value to control the randomness of the AI's responses. Default is `""`.

### Attributes
* `API_ENDPOINT` (str): The primary API endpoint for chat completions.
* `API_ENDPOINT_UNFILTERED` (str): An unfiltered API endpoint for chat completions.
* `API_ENDPOINT_BACKUP` (str): A backup API endpoint, defaulting to the WebRaft API.
* `systemPrompt` (str): The system prompt for guiding AI responses.
* `modelsList` (arr): A list of supported AI models.
* `API_BACKUP_KEY` (str): Your backup API key.
* `model` (str): The selected AI model for chat interactions.
* `temperature` (str): The temparature value for controlling AI response randomness

## Methods
### `setSystemPrompt(newPrompt)`
Sets the system prompt for guiding AI responses
* **Parameters:**
* `newPrompt` (str): The new system prompt.
### `setTemp(newTemp)`
Sets the system prompt for guiding AI responses
* **Parameters:**
* `newTemp` (number): The new temperature value. Must be between 0 and 1.
### `changeBackupEndpoint(newEndpoint)`
Changes the backup API endpoint.
* **Parameters:**
* `endpoint` (str): The new backup API endpoint.
### `async sendMessage(userName, userMessage)`
Sends a chat message using the primary API endpoint.
* **Parameters:**
* `userName` (str): The name of the user sending the prompt.
* `userMessage` (str): The prompt to be sent
### `async sendUnfilteredMessage(userName, userMessage)`
Sends a chat message using the unfiltered API endpoint.
* **Parameters:**
* `userName` (str): The name of the user sending the prompt.
* `userMessage` (str): The prompt to be sent
### `async sendBackupMessage(userName, userMessage)`
Sends a chat message using the backup API endpoint.
* **Parameters:**
* `userName` (str): The name of the user sending the prompt.
* `userMessage` (str): The prompt to be sent

## Usage Examples
```js
/**
 * Main program is run here. 
 * The following code snippet is an example of how to make a simple
 * API call using the zukiChat class, where a message is sent to 
 * an LLM (in this case GPT-3) and a response is printed to the console.
 */

import { ZukiCall } from "./Modules/ZukiCall.js";
/**
 * You only need to import the ZukiCall class to access the rest of the wrapper. 
 * If JavaScript can't find the folder, make sure you have a package.json file
 * in the same directory level and has this written in it:
 * { "type": "module"} 
 */

const API_KEY = ""; //As usual, set this value to your API key.
const API_BACKUP_KEY = ""; //Set this value to your backup API key, if you have one (optional).

//The ZukiCall class handles sending and receiving messages to our LLM with the API.

let zukiAI = new ZukiCall(API_KEY, API_BACKUP_KEY);
//By default the chat model is gpt-3.5-turbo if the second function parameter is not defined upon intialization.
//By default the system prompt (third function parameter) is "You are a helpful assistant", this can be changed later with .zukiChat.setSystemPrompt().

let chatResponse = await zukiAI.zukiChat.sendMessage("Sabs", "Hey, how's it going?");
/**
 * To call the unfiltered endpoint, use .zukiChat.sendUnfilteredMessage().
 * If you have a backup API endpoint, first set it as a backup using .zukiChat.changeBackupEndpoint("backup-endpoint"),
 *  then call .zukiChat.sendBackupMessage().
 */


//Note: If you want to use a model that the wrapper doesn't recognize, use zukAI.models_list.push("model-name");

console.log("Chat Response: ", chatResponse); //Response will be printed in the console.
//To change the temperature of the model, call .zukiChat.setTemp(). The value by default is 0.7.

//Generate an image with the prompt "A grey tabby cat".
let imageUrl = await zukiAI.zukiImage.generateImage("A grey tabby cat.");
console.log("Image Url: ", imageUrl); //The response is returned as a url to the image.

//Note: If you have a backup API endpoint for images too, first set it as a backup using .zukiImage.changeBackupEndpoint(),
//then to generate an image from your backup endpoint, use .zukiImage.generateBackupImage()
```
## Note
* Ensure you have the necessary permissions and the API keys to use the ZukiJourney API.