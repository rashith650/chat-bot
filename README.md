# chatbot
```
import random

class ChatBot:
    def __init__(self):
        # patterns MUST be a dict so .items() works
        self.patterns = {
            "greeting": {
                "patterns": ["hi", "hello", "hey"],
                "responses": [
                    "Hello! How can I help you?",
                    "Hi there!",
                    "Hey! What’s up?"
                ]
            },
            "bye": {
                "patterns": ["bye", "goodbye", "see you"],
                "responses": [
                    "Goodbye!",
                    "See you later!",
                    "Bye! Take care."
                ]
            },
            "how_are_you": {
                "patterns": ["how are you", "how r u", "how are u"],
                "responses": [
                    "I'm just code, but I'm doing great!",
                    "I'm fine, thanks for asking!",
                    "Running smoothly!"
                ]
            },
            "default": {
                "patterns": [],
                "responses": [
                    "I didn't understand that.",
                    "Can you rephrase?",
                    "I'm not sure what you mean."
                ]
            }
        }

    def get_response(self, user_input):
        text = user_input.lower()

        # loop through each intent and its data
        for intent, data in self.patterns.items():
            if intent == "default":
                continue
            for pattern in data["patterns"]:
                if pattern in text:
                    return random.choice(data["responses"])

        # fallback if nothing matched
        return random.choice(self.patterns["default"]["responses"])


if __name__ == "__main__":
    bot = ChatBot()
    print("============================")
    print("Type 'bye' to exit.\n")

    while True:
        user = input("You: ")
        if user.lower() == "bye":
            print("Bot: Goodbye!")
            break

        reply = bot.get_response(user)
        print("Bot:", reply)
```



result:

<img width="1037" height="258" alt="Screenshot 2025-11-15 090646" src="https://github.com/user-attachments/assets/8573198b-9a47-440a-b646-36dcb8153cd8" />









