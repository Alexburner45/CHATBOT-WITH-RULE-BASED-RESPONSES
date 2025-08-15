# CHATBOT-WITH-RULE-BASED-RESPONSES
THIS FILE CONTAINS THE PROJECTS FOR CODESOFT 
# Simple Rule-Based Chatbot

print("🤖 Chatbot: Hello! I’m your assistant. Type 'bye' to exit.")

while True:
    user_input = input("You: ").lower()  # Convert to lowercase for easier matching

    # Exit condition
    if user_input in ["bye", "exit", "quit"]:
        print("🤖 Chatbot: Goodbye! Have a great day 😊")
        break

    # Rule-based responses
    elif "hello" in user_input or "hi" in user_input:
        print("🤖 Chatbot: Hi there! How can I help you?")
    
    elif "how are you" in user_input:
        print("🤖 Chatbot: I’m doing great, thanks for asking! How about you?")
    
    elif "your name" in user_input:
        print("🤖 Chatbot: I’m just a simple chatbot, but you can call me ChatBuddy.")
    
    elif "time" in user_input:
        from datetime import datetime
        print("🤖 Chatbot: The current time is", datetime.now().strftime("%H:%M:%S"))
    
    elif "date" in user_input:
        from datetime import datetime
        print("🤖 Chatbot: Today’s date is", datetime.now().strftime("%Y-%m-%d"))
    
    elif "joke" in user_input:
        print("🤖 Chatbot: Why don’t skeletons fight each other? Because they don’t have the guts! 😂")
    
    else:
        print("🤖 Chatbot: I’m not sure I understand. Could you rephrase?")
