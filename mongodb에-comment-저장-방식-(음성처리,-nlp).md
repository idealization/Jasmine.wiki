## 음성처리
- volume_comment & volume_image: 목소리 크기에 대한 코멘트 및 그래프   
- speed_comment & speed_image: 목소리 속도에 대한 코멘트 및 그래프   
- pronunciation_comment & pronunciation_image: 발음 정확도에 대한 코멘트 및 그래프   
> mongodb myFistDatabase 디비 안에 **audio_result 컬렉션**에 저장

## nlp 
- variety_comment: 어휘다양성에 대한 코멘트   
- sentcount_comment & sentcount_image: 문장 길이 통계에 대한 코멘트 및 그래프   
- keywords_comment, wordcloud_keyword_image: 키워드에 대한 코멘트 및 이미지   
- stopwords_comment, wordcloud_stopword_image: 불용어에 대한 코멘트 및 이미지   
- countwords_comment, wordcloud_countword_image: 자주 쓴 단어에 대한 코멘트 및 이미지   
> mongodb myFistDatabase 디비 안에 **text_result 컬렉션**에 저장