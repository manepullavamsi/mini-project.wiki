### >**``** Welcome to Universal Translator> 
 I am very glad to explain my project Where the user is allowed to give input in language English he is allowed to input in  Three formats that can be:
**                       1. Live voice **
                       **2. Audio file **
                       **3. Text Entered by user**
1. If a user chooses option one(1) then we use Python module _Speech_recognition_ this module where in this module we have recognized method by using this we are going to recognize the user's voice and then we convert it into text by using recognize method in Speech_recognize module.
Code:`import speech_recognition as sr`
       `r = sr.Recognizer()`
    `with sr.Microphone() as source:`
        `print("Speak Anything :")`
        `audio = r.listen(source)`
        `try:`
            `text = r.recognize_google(audio)`
            `print("You said : {}".format(text))`
        `except:`
            `print("Sorry could not recognize what you said")`
    `recognized_text=text`
2. If user chooses an option Two we use > **IBM Specch to text Translator **  After converting user Audio file into text This Can be Done by Following:
`                          url_speechtotext = "https://api.eu-gb.speech-to-text.watson.cloud.ibm.com/instances/1722eacb-4b3b-4918-bb09-f7622afdcb57"#replace speech _to_text urlwhich had copied after creating speech to text service in IBM Cloud`
      
    `api_key_speechtotext = "nf_XpCHUiwQQAVnO7l2GLmlVUzgRQFk3SI-cDYxBzw1A"`
    `authenticator = IAMAuthenticator(api_key_speechtotext)`
    `s2t = SpeechToTextV1(authenticator=authenticator)`
    `s2t.set_service_url(url_speechtotext)`
    `filename='Audio.mp3'`
    `with open(filename, mode="rb")  as wav:`
        `response = s2t.recognize(audio=wav, content_type='audio/mp3')`
    `response.result`
    `json_normalize(response.result['results'],"alternatives")`
    `response`
    `recognized_text=response.result['results'][0]["alternatives"][0]["transcript"]`
    `print(type(recognized_text))`
    `print(recognized_text)`
3. If user chooses option Three we are lucky because user reduced lot of all converting from voice to text all operations 
we use Follwing code:
                   `recognized_text=str(input("Enter a text to convert French or Spanish\n"))#text manually` 
***


# Now we are using Translator we have input in text format :
                                                Now we follow a sequence of steps to Translate language we use Language Translator API by IBM we use the following Script to do this Task:
                                                ``url_translator='https://api.eu-gb.language-translator.watson.cloud.ibm.com/instances/ebb9677b-6b06-4b91-8990-432553e659f0'`
`apikey_translator='p_NArNzxcsSNie7oOMud9sHg3tZ1RubejGKxluVkmK_5'`
`version_lt='2018-05-01'`
`authenticator = IAMAuthenticator(apikey_translator)`
`language_translator = LanguageTranslatorV3(version=version_lt,authenticator=authenticator)`
`language_translator.set_service_url(url_translator)`
`language_translator`


`json_normalize(language_translator.list_identifiable_languages().get_result(), "languages")`


`print("Enter 1.for spanish\n2.for french\n")`
`i=int(input("enter a response : "))`
`if(i==1):`
    `translation_response = language_translator.translate(text=recognized_text, model_id="en-es")`
    `translation_response`

    `translation=translation_response.get_result()`
    `translation`
    `sp=spanish_translation =translation['translations'][0]['translation']`
    `spanish_translation`
    `print("Spanish text is : ",sp,"\n\n")`
`else:`
    `French_translation=language_translator.translate(text=recognized_text , model_id="en-fr").get_result()`
    `re=French_translation['translations'][0]['translation']`
    `print("French text is : ",re)``
   


***
                           > ## _Thank you for Reading Have a Good Day_