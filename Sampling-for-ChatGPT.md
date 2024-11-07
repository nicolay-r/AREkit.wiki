<p align="center">
    <img src="https://user-images.githubusercontent.com/14871187/220672688-2af3338b-02f0-4c44-b384-2ef17b64784f.png">
</p>
<p align="center">
  <img src="https://img.shields.io/badge/AREkit-0.23.1-green.svg">
</p>


Recent advances of chatbot development and [its application in Stance Detection](https://arxiv.org/pdf/2212.14548.pdf)
 domain makes prompt-based studies even more relevant as before. 
Due to the simplicity of syntax constructure of English texts and leveraged amount of data, makes it the main in the sense of deepest understanding of the questions to the best of my personal knowledge at present. 
Everything mentioned above makes the further advances of prompting application for ChatGPT in this field become very important.

In order to perform the latter, a side-project [arekit-ss](https://github.com/nicolay-r/arekit-prompt-sampler) for sampling large documents into small piece of texts with further translation and wrapping into promptings:

In AREkit since `0.23.1`, [we provide](https://github.com/nicolay-r/AREkit/blob/0.23.1-rc/arekit/contrib/prompt/sample.py) `PromptedSampleRowProvider` for prompting.

**Update 07/11/2024:** The application of the ChatGPT for the data extracted via `arekit-ss` is depicted in the [following `llm-prompt-checking` project](https://github.com/nicolay-r/llm-prompt-checking)