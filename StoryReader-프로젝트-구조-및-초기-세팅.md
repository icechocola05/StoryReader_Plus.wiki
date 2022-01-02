**1. 프로젝트 환경**

![Untitled](https://user-images.githubusercontent.com/59546983/147869685-06fa8ff6-bc61-4002-bd29-e7044158b0e1.png)

*cos.jar, json-simple-1.1.1.jar 설정 추가해야함.

(프로젝트 우클릭→Build Path에서 설정)

**2. StoryReader 프로젝트 구조** (페이지 기능 및 순서에 따라 작성함)

```
/View
	/introducePage
		|--index.jsp
		|--explain.jsp
	/makeStory
		|--chooseInput.jsp
		|--fileInput.jsp
		|--textInput.jsp
		|--confirmFile.jsp
		|--setting.jsp
		|--display.jsp
		|--lastPage.jsp
	/manageStory
		|--mypage.jsp
		|--mydisplay.jsp
		|--edit.jsp
	/User
		|--join.jsp
		|--login.jsp

/Controller
	/makeStory
		|--uploadFile.java
		|--confirmScript.java
		|--getPreListen.java
		|--setVoiceEmotion.java
		|--makeJson.java
		|--TTSConnection.java
		|--readScript.java
	/manageStory
		|--loadMyPage.java
		|--loadMyScript.java
		|--EditStory.java
		|--editVooiceEmotion.java
		|--DeleteStory.java
	/User
		|--doLogout.java
		|--doLogin.java
		|--doLogout.java

/Model
	|--SettingModel.java
	|--SentenceModel.java
	|--StoryModel.java

/DAO, DTO
	|--Story
	|--Sentence
	|--User
	|--Voice
	|--Emotion
```