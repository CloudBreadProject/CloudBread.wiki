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


### 데모 서버 페이스북 테스트 토큰
데모 서버를 사용 할 시, 개인 페이스북 아이디를 사용하지 말고 꼭 아래 토큰을 사용해주세요!
```
EAAC8oNCMYl0BAMO5SYDdFSNH0Natfyz36zPzoIn61sZCX0IaQPRwZBTyjBWnlxyiD7nBozeuSx30LZBGhUiESCB3Bg6U9mWlOhIZAB96PrxxDrg8z9s8re9ZCGZCia6NDDnWFKd81Qsy4ZBZBqPEVWpTULyyqZB0WjbwZD

EAAC8oNCMYl0BAHEY7rzRRDHiVEhZCthoIlfvEFbjUQqFWjLOPtbMqMDqupyld2UIM9zfMaxKQKoHOlrHFGjT9lFDzRFVmxFUe8elzLzqZBdnxJdP9Co67NzK3ncn60bnnvTqOhE51IHVZBE6wGeS8Lf5lhbdZBgZD

EAAC8oNCMYl0BAOPTFCesOsHJYRDyscnkoZBU87ZCJWS0LaoFBAnZBGpOsNZCfka2KZBSld8IPzBPm5DDcUuwc6uswUs0oJjN976RZAr5hmZAgvE85pwMXzWkUR3K6WJRrZASGZBGVZAda6idPqKDeqgWW1uhKlFPtncQ0ZD

EAAC8oNCMYl0BAPnuzWYfLycvEJdwAQ8jHneNsKGPOQI0P8yUHKtnBN90anfZAVEDctwR6bNU3m5uFS3qENl4uSjTPLQUrZBEhtcxcCvTlSbiXVeZB8qvzVt7WvCc80NclxAEpNp6AZBgPBmpqC56rZAGSoRwsNH1YMZAyscgPpYgZDZD

EAAC8oNCMYl0BAAEmXmf64Sov70Me3oBDU8vo43Nr3uZC4onVgrvAaZCes5d35ITfgPeZBf3OXgImSfBmj5bQIqPIgmmFBQGeQKRISZBxiqGMnKoVFZBqWFxbp9ZCxGYZAkbIFm3S6HlNLZAjfgep6SuCdAAE313WzStegJMB4XWC9gZDZD

EAAC8oNCMYl0BAFXwtNfZA0PA8kqxXZAMt4ZCtvZCkhniLXZC2cbZApo0qX3peuZAhCJEMTjJYZCEkwVPTWsabg77vzBkMxsSMjtrLYhGrZBJZAj7sQSBwDgF4SRUlZBZBGODn5ucGuBNWETJSQCXVLZAFfmwA9ZB5u2M33qTsZD

EAAC8oNCMYl0BAFXwtNfZA0PA8kqxXZAMt4ZCtvZCkhniLXZC2cbZApo0qX3peuZAhCJEMTjJYZCEkwVPTWsabg77vzBkMxsSMjtrLYhGrZBJZAj7sQSBwDgF4SRUlZBZBGODn5ucGuBNWETJSQCXVLZAFfmwA9ZB5u2M33qTsZD

EAAC8oNCMYl0BAOl1RxtMTYXbJMLe3Rr6SoWj2G8mOn6q3KeG0Jk31Icuh6GhYh4ZAiZBafBQZBZAajdcefSpzMrgEPgYhsu8qGbk2ybxJ0CiKGepLF2ncuXWCJjosukBqWGUdwYoguosZCDZBjE9zAyZBpUdWyFiyQZD

EAAC8oNCMYl0BAHDHaGDoZACvhqWgd8Wum4vn7ery4PdFedjRqkUYycMeXABABZAZAFQP9ZA2VTYk1ZANxqWBApVRmayUFTa0EwQ3Rbzvb5knYLMYnWPsRYUOfmr8c7VU9q7kfv8H0q9ZBgqaxQPvXSYC3rPsAcY6na9VPFqjJexwZDZD

EAAC8oNCMYl0BAD835yzOCbYfZAb9RyPVT75gKS3vgBLu2VQYfD8M97T60cMIuccUcZA7b4Vr3lMa7ZAjLNgb7mb9JM2P6eAPa22lDMfJGw9UJIzOXYS1U6EvCjTlZC0SJLxN35nkZCZAzUO7OxkRJ0aCLfhxqXeoIZD

EAAC8oNCMYl0BADGUdYmNROnoHu0MZCfi52eMkgBeIKvjjqFFvVILUUp9DzEtQKs3ud1pfdrnZCGbp6R8mCZBrBHFX5VGBTQJQNwNUox5sEZCJIIpbTNH5bDwvsDjUCXEwcYGWer0KyMGt4ZCOxOgsYRPtIx7dfbwZD

EAAC8oNCMYl0BAKIH5gy565BQfymXKWZBgGG9RizDbUCbCWkkaFPMucHOPwRVZB2rU0PeeN6lbTnwrwKw23ZAZBYPuYl9TqZA153cvqGBbpLUGhZCIkmDJsFvcfEeHBYzxEvC1bLiecZCiNf5LTaDmSzJIwfXiq8UXkZD

EAAC8oNCMYl0BAKRQFWc8ZAkDjZAjfrITIjFZAIbtDxckje6qcCNgvwIBzxbs5Ik3hAWYEPTQKdaaUBifMZBWn8mSwdxhoXAveF9yBxceGqTiZC61WViSwLVpTZCvKH4EyGzRWUi1LzxFWyZCZCiijZCYVQcXl2rPP9ZCFYqiYfHKsVHQZDZD

EAAC8oNCMYl0BAGrWDyZCeqdpp0qViFe1ZC2HZADSDkFBh0FLZBaKiigR7jza7liF4ErgQVGCXLbcSiaJ0KtOtQAgx87jf0mY7j63lrxiABxzOthEE3wQL4T1vRBh8euRFicDhUiAJzk8M8bAxecm3qC9pe5WvE2MqYl88k04XAZDZD

EAAC8oNCMYl0BAPLvygQVZBMWdfcWefIGkkOjb0qlQHywKSXW6EvwIFp3bYBE5x4NEoV42OhXRnoA2fPNB0brZCotVnmdA9aDm7LHG2vrrhoYlASVbbqM68qH1AT1ZA6sQDJ0vpZA59LTls1rD8IvFOR2MSFtMgAZD

EAAC8oNCMYl0BALwm3pckFsCRKDPjQkOmxRH1MowZBNel25KZBnNI57xcyiLX4JvuS07kHjHFQMoCPnMZAaUUOtWPxtZBlvGAwtzBvJmZCuAyI5qWvpWCiyRS9pOYMjUZA9Wlcal6nXZBQ9pBJZCUFyQGGjyG0ZCN7z3MZD

EAAC8oNCMYl0BAKghQQEYr1g1pz0XIbeTBzy01qZBi2pWq4s8KNFH50lRrRUKxf5hkDtFncKFwJ7k37EJLEEjWZCHDb7df1sOqZAVqwBmrENEkKp66K7sHPJcS90hxi0RHbBwceFjjExkA6i9ZCLSfUzgOCMS3BHKLEW3dBVVwAZDZD

EAAC8oNCMYl0BACtFdMimZBBUAQR5aFwyhhLmwhCzqaRJOVkUpdHKDnQ82uxU5qH50fhB9W0pyB4b82Vo3HJZBdzN0D5niCG8hMl9NMWFZBZAupkDnoQ3ZC8TZBV9FsqRjgwchn7ocFeDxMHv3DsuCfatVQwcqZCJSgZD
```