## 4. Facebook 앱 추가 및 Azure Mobile App 에 Facebook 등록하기 (생략)

1. Facebook에 앱 추가하기
2. Azure Mobile App 에 페이스북 앱 추가하기

아래 사이트에서 자세하게 볼 수 있습니다.
https://azure.microsoft.com/ko-kr/documentation/articles/mobile-services-how-to-register-facebook-authentication/

중요
Advanced 탭을 클릭하고, Valid OAuth redirect URIs에 아래URL 형식 입력한 다음 Save Changes를 클릭합니다.
https://[mobile_service].azure-mobile.net/login/facebook

## 5. Facebook SDK 를 이용한 로그인 구현

```
Facebook App ID : 207398879650397
```

3. SDK 다운로드 하기 (https://developers.facebook.com/docs/unity)
4. Unity 프로젝트에 SDK 추가하기 (위 사이트의 Getting Started 참고)
5. loginGame 에서 버튼 클릭했을 때, Facebook Permission 받아오도록 구현 (위 사이트의 Example 참고해서 FacebookLoginScript 구현)

```c#
using UnityEngine;
using System.Collections;
using System.Collections.Generic;
using Facebook.Unity;
using UnityEngine.SceneManagement;


public class FacebookLoginScript : MonoBehaviour {

    // Awake function from Unity's MonoBehavior
    void Awake()
    {
        if (!FB.IsInitialized)
        {
            // Initialize the Facebook SDK
            FB.Init(InitCallback, OnHideUnity);
        }
        else {
            // Already initialized, signal an app activation App Event
            FB.ActivateApp();
        }
    }

    private void InitCallback()
    {
        if (FB.IsInitialized)
        {
            // Signal an app activation App Event
            FB.ActivateApp();
            // Continue with Facebook SDK
            // ...
        }
        else {
            Debug.Log("Failed to Initialize the Facebook SDK");
        }
    }

    private void LoginwithPermissions()
    {
        var perms = new List<string>() { "public_profile", "email", "user_friends" };
        FB.LogInWithReadPermissions(perms, AuthCallback);
    }

    private void AuthCallback(ILoginResult result)
    {
        if (FB.IsLoggedIn)
        {
            // AccessToken class will have session details
            var aToken = Facebook.Unity.AccessToken.CurrentAccessToken;
            // Print current access token's User ID
            Debug.Log(aToken.UserId);
            // Print current access token's granted permissions
            foreach (string perm in aToken.Permissions)
            {
                Debug.Log(perm);
            }

            // 유저 이름(닉네임) 불러오기
            FB.API("me?fields=name", HttpMethod.GET, NameCallBack);


            // 인증 토큰 가져오기
            // TODO : CloudBread 클래스 생성 후, Login API 호출

        }
        else {
            Debug.Log("User cancelled login");
        }
    }

    public void StartGame()
    {
        SceneManager.LoadScene("mainGame");
    }

    private void NameCallBack(IGraphResult result)
    {
        string userName = (string)result.ResultDictionary["name"];
        print(userName + "님 안녕하세요^^");
        PlayerPrefs.SetString("nickName", userName);
    }

    private void OnHideUnity(bool isGameShown)
    {
        if (!isGameShown)
        {
            // Pause the game - we will need to hide
            Time.timeScale = 0;
        }
        else {
            // Resume the game - we're getting focus again
            Time.timeScale = 1;
        }
    }

    public void FacebookLoginBtnClick()
    {
        if (!FB.IsLoggedIn)
            LoginwithPermissions();
    }
}
```

페이스북 SDK 를 사용하여 로그인 성공했을 때
![Facebook Login Success](Resources/FlappyBirdGame/image010.png)


지금까지 페이스북 SDK 를 사용하여 User Access Token, User ID, User Name 을 받는 것을 진행하였습니다.
앞으로 이어질 내용에서는 Http Rest 통신을 사용하여 애저 인증을 사용하는 것과 CloudBread 서버를 사용하는 것에 대해 자세히 다루겠습니다.


## 페이스북 참조
Access Token
```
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
```