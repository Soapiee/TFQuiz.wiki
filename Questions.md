If you need a clean copy of the config, get it [here](https://github.com/Soapiee/TFQuiz/blob/master/core/src/main/resources/questions.yml)


    Questions:
      1:
        Question: "'A' is the most common letter used in the English language"
        Answer: False
        Correction_Message: "'E' is the most common letter used in the English language"

| Field  | Description |
| ------------- | ------------- |
| `1:` | The question identifier, make sure theyre all unique |
| `Question:` | Write out the question that you want to be sent to players |
| `Answer:` | The correct answer to the question. `true` or `false` |
| `Correction_Message:` | This message is sent after the answer is revealed. Set to `Correction_Message: ""` if you don't want one. |