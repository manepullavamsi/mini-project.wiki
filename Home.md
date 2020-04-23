### >**``** Welcome to Universal Translator> 
# I am very glad to explain my project Where the user is allowed to give input in language English he is allowed to input in  Three formats that can be:
                       1. Live voice 
                       2. Audio file 
                       3. Text Entered by user
# If a user chooses option one(1) then we use Python module Speech_recognition this module where in this module we have recognized method by using this we are going to recognize the user's voice and then we convert it into text by using recognize method in Speech_recognize module.
Code:`import speech_recognition as sr`
      ` r = sr.Recognizer()
    with sr.Microphone() as source:
        print("Speak Anything :")
        audio = r.listen(source)
        try:
            text = r.recognize_google(audio)
            print("You said : {}".format(text))
        except:
            print("Sorry could not recognize what you said")
    recognized_text=text`