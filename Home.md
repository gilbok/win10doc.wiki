# 윈도우10 - App to App Communication과 App Services

앱은 섬이 아니다. 윈도우 10은 앱들 사이에 소통이 가능하게 하는 여러가지 기술을 제공하고 있다. 이번 특집호에서는 그 중 App to App Communication과 App Services에 대해 지면을 할애하였다.

## App to App Commuication

### 커스텀 스키마(scheme)를 이용한 앱연결

커스텀 스키마는 96년에 등장하여 현재는 광범위하게 쓰이고 있다. spotify:// 이런 것이 커스텀 스키마의 예이다. spotify://는 어디서든 Spotify 앱을 띄워준다. 그 밖에도 웹페이지를 탐색하다가 어떤 링크를 눌렀더니, 해당 플랫폼이 제공하는 스토어로 연결이 되는 경험을 해봤을 것이다. 이것 역시 커스텀 스키마에 의한 작동하는 것이다. 커스텀 스키마에 관련한 신흥 산업 표준이 궁금하다면 다음 목록을 참고하면 좋다.

* http://applinks.org
* http://www.bing.com/dev/en-us/applink
* https://developers.google.com/app-indexing/webmasters/server


### 스키마 중복 피하기
 그런데 사용자의 기기에는 같은 커스텀 스키마를 가지고 있는 앱이 두 가지 이상 존재할 수 있다. 이럴 때는 보통 운영체제가 같은 스키마를 지원하는 앱들의 목록을 사용자에게 보여주고, 사용자가 선택을 할 수 있게 해 주고 있다. 그런데 연결되는 두 앱이 모두 내가 만든 앱이라서 번에 콕 찝어서 내 앱에 연결하고 싶다면 방법이 있다. 바로 **TargetApplicationPackageFamilyName**를 지정하는 방법이다.

```cs
var options = new LauncherOptions();
options.TargetApplicationPackageFamilyName= "Gilbert.MyApp";
await Launcher.LaunchUriAsync(new Uri("myapp:?Oh=yes"), options);
```

앱이 가지고 있는 패키지 패밀리 이름은 아래처럼 우아하게 얻을 수 있다.

```cs
private string GetPackageFamilyName()
{
  return Windows.ApplicationModel.Package.Current.Id.FamilyName;
}
```

### 파일 실어 보내기

**SharedStorageAccessManager**를 이용하면, 특정 파일을 다른 앱에 전달할 수 있다. 
우선 파일을 보내는 앱1에는 아래와 같은 코드가 필요하다.
```cs
var options = new LauncherOptions();
options.TargetApplicationPackageFamilyName= "Gilbert.MyApp";
string thumbnailToken = SharedStorageAccessManager.AddFile (myFile);
var launchUri = new Uri("myapp:?Oh=yes&file=" + thumbnailToken);
await Launcher.LaunchUriAsync(launchUri, options);
```

파일을 받는 앱2에는 아래와 같은 코드가 필요하다. **OnActivated** override 함수 안에 구현하는 것에 주목하라.
```cs
protected override async void OnActivated(IActivatedEventArgs args)
{
    var protocolArgs = args as ProtocolActivatedEventArgs;

    var queryStrings = new WwwFormUrlDecoder(protocolArgs.Uri.Query);
    
    // queryStrings으로부터 fileToken 값을 추출한다
    string fileToken = queryStrings.GetFirstValueByName("file");

    if (string.IsNullOrEmpty(fileToken) == false)
    {
        // fileToken을 이용하여 file을 얻는다
        var file = await
            SharedStorageAccessManager.RedeemTokenForFileAsync(fileToken));
    }
}
```

### 특정 스키마 지원여부 확인하기

앱에서 mailto:란 스키마를 활성화할 수 있는지 확인하고 싶다면, 아래와 같은 코드를 사용한다.

```cs
var queryUri = new Uri("mailto:");
await Launcher.QueryUriSupportAsync(queryUri, LaunchQuerySupportType.Uri);
```

이때 **QueryUriSupportAsync**가 반환하는 QueryUriSupportStatus 열거형은 다음과 같다.

멤버 | 값 | 설명
--- | --- | ---
Success | 0 | 앱이 이 Uri를 지원한다.
AppNotInstalled | 1 | 이 Uri를 지원하는 앱이 기기에 전혀 없다.
AppUnavailable | 2 | 이 Uri를 지원하는 앱이 스토어에 등록된 업데이트를 기다리고 있거나, 지금은 사용할 수 없는 어떤 이동식 디스크에 설치되었다하는 등의 상태이다.
ProtocolUnavailable | 3 | 어플리케이션이 설치되었지만, 이 Uri를 지원하지 않는다.
Unknown | 4 | 알 수 없는 에러가 발생

### 특정 스키마 지원하는 앱 열거하기

다음 코드를 통해 사용자 디바이스로부터 특정 스키마를 지원하는 앱들의 목록을 얻어올 수 있다.

```cs
var customSchemeHandlers = await Launcher.FindUriSchemeHandlersAsync("myapp");
```

또, 특정 파일 타입을 지원하는 앱의 목록이 궁금하다면 아래 코드처럼 하면된다.

```cs
var fileTypeHandlers = await Launcher.FindFileTypeHandlersAsync(".mp3");
```

### 결과물을 반환받을 목적으로 앱 띄우기

QR코드를 읽는 기능을 전문적으로 하는 간단한 앱을 하나 만들었다고 가정하자. 그리고 추가로 만들고 있는 여러 앱에서 이 기능을 이용하고 싶다고 가정하자. 이런 경우 다음과 같이 하면, QR코드를 읽어들인 결과물을 받기 위해 그 앱을 띄울 수 있다. 

```cs
var options = new LauncherOptions();
options.TargetApplicationPackageFamilyName= "Gilbert.MyApp";
Launcher.LaunchUriForResultsAsync(new Uri("myapp-forresults:?Oh=yes"), options);

```

물론 이 기능은 일방적인 것이 아니라서 QR코드를 읽는 기능이 있는 앱에는 OnActivated 안에 다음과 같은 코드가 준비되어 있어야 한다.
**ValueSet**이란 간단한 클래스를 기억하자.

```cs
protected override void OnActivated(IActivatedEventArgs args)
{
	// if 대신 switch 문을 쓰게될 확률이 크지만,
    // 소개하는 내용에 초점을 맞추기 위해 코드를 간소화했다.
	if (args.Kind == ActivationKind.ProtocalForResults)
    {
        var resultData = new ValueSet();
        resultData.Add("Result", value);
        
        var protocolArgs = args as ProtocolForResultsActivatedEventArgs;
        protocolArgs.ProtocolForResultsOperation.ReportCompleted(resultData);
    }
}
```

### 보너스: 설정앱 띄우기

개발하고 있는 앱이 사용자가 시시때때로 허용해줘야 하는 기능을 이용하고 있을 때, 만약 이 기능이 꺼져있으면, 아주 친절하게 그 기능을 켤 수 있는 설정 특정페이지를 바로 띄워준다면 좋지 않겠는가? 설정을 위한 커스텀 스키마인 ms-settings:를 이용하면 그럴 수 있다.

아래 코드는 와이파이 사용/사용 안함 설정을 할 수 있는 화면을 바로 노출해준다.

```cs
await Launcher.LaunchUriAsync(new Uri("ms-settings://network/wifi"));
```

여기서 다룬 와이파이 외 다양한 설정에 대한 스키마 정보는 아래 링크를 참고하라.

* http://bit.ly/1Hy5cDb

## App Services

자, 이제 앱서비스로 넘어가보자. 앱서비스를 이용하여 스토어앱은 다른 스토어앱에게 서비스를 제공할 수 있다. 디바이스에서 돌고있는 웹서비스 정도로 상상해 보면 이해가 쉽다.

### 앱서비스 연결

앱A가 앱서비스와 함께 패키징된 앱B의 서비스에 접근하는 코드는 다음과 같다.

```cs
var conn = new AppServiceConnection();
conn.AppServiceName = "UltraGreatAppService";
conn.PackageFamilyName = "Gilbert.MyApp";
var status = await conn.OpenAsync();
```

맨 마지막 줄에 반환받는 status는 AppServiceConnectionStatus 열거형으로 다음과 같은 값을 가질 수 있다.

멤버 | 값 | 설명
--- | --- | ---
Success | 0 | 앱서비스로의 연결이 성공적으로 열렸다.
AppNotInstalled | 1 | 연결을 시도하고 있는 해당 앱서비스를 위한 앱이 설치되지 않았다.
AppUnavailable | 2 | 연결을 시도하고 있는 해당 앱서비스를 위한 앱이 잠시 사용불가하다.
AppServiceUnavailable | 3 | 해당 PackageFamilyName을 가진 앱이 설치가 되어 이용이 가능하지만, 해당 서비스를 지원한다고 선언되어 있지 않다.
Unknown | 4 | 알 수 없는 에러

### 앱서비스 소통

위에서 연 앱서비스 연결을 이용하여, 메세지를 주고 받는 코드는 다음과 같다.

```cs
var message = new ValueSet();
message.Add("Greeting", "Hi, there");
var response = await conn.SendMessageAsync(message);
conn.Dispose();
```

### 다수의 앱과 연결되는 앱서비스

앱A와 앱B가 앱C의 앱서비스에 연결을 시도하면, 운영체제는 앱C의 앱서비스를 백그라운드 태스크로 각각 띄워서 이에 대한 연결을 각각 지원한다.

#### 시나리오: 데이터 풀링(Pulling)

피플(People)앱은 친구들의 소셜 스트림을 얻어오기 위해, 트위터앱이나 페이스북앱의 앱서비스에 소셜 스트림 데이터를 요청하여 소비할 수 있다.

#### 시나리오: 캐시 데이터 공유

빙맵(bing maps) 앱이 제공하는 앱서비스를 이용해, 빙맵앱이 캐시해 놓은 데이터를 코타나나 우버앱 같이 지도 데이터를 이용하는 앱에서 소비할 수 있다.

#### 시나리오: 하드웨어 접근

공식적인 밴드(Microsoft Band)앱은 Microsoft Band와 블루투스 또는 NFC로 통신할 수 있는 기능을 가지고 있다. 그리고 이것을 앱서비스로 제공하여, 다른 앱들이 직접 Microsoft Band와 통신하는 기능이 업더라도, 소통이 가능하게끔 만들어준다.

#### 시나리오: 엔터프라이즈 솔루션

제품 스캔을 담당하는 앱이 바코드 스캐너와 통신하는 기능을 품고, 이것을 앱서비스로 노출하고,
재고관리 앱이 재고관리 서비스와 연동하고, 이것을 앱서비스로 노출하고,
마지막으로 결제앱이 결제서비스와 연동하고, 이것을 앱서비스로 노출한다면,
서로의 기능을 강력하게 연결하는 그런 솔루션군 형태가 될 수 있다.

### 앱서비스 디버깅

(그림)

앱서비스 디버깅을 위해서는 다음과 같은 순서를 따른다.

1. 디버깅하고 싶은 앱서비스 코드에 중단점을 추가한다.
2. 프로젝트 설정 창을 띄우고, Debug 섹션에서 "Do not launch, but debug my code when it starts" 체크 박스에 체크한다.
3. 앱서비스를 포함한 앱을 디버그 모드로 실행(F5)한다. 이 때 아무일도 일어나지 않는다.
4. 이 앱서비스를 소비하기 위해 연결을 시도하는 다른 앱을 실행한다.
5. 디버거가 달라붙어, 중단점을 걸어놓은 코드를 하이라이트 해준다.

### 앱서비스의 일생

* 앱서비스는 다른 앱의 요청 시에 활성화된다.
* 앱서비스 연결을 Dispose할 때 서비스가 종료된다.
* 앱서비스에 연결한 앱이 중단되면, 그 앱에 의해 활성화된 앱서비스는 종료될 수 있다.
* 리소스 부족에 의해 앱서비스라 뜨지 않거나, 종료될 수 있다. 

## 보너스: Publisher Cache Folders

한 퍼블리셔가 윈도우 스토어에 여러 개의 앱을 가지고 있을 때, 이 앱들 사이에 공통의 데이터나 설정을 공유할 수 있게 해주는 기술이다.

여러분이 이 기술을 이용할 때, 몇 가지만 명심하면 된다.

  * 앱들은 같은 퍼블리셔를 통해 배포되어야 Publisher Cache Folders를 읽고/쓰고 이용할 수 있다.
  * 저장소의 위치는 그 퍼블리셔의 첫 앱이 설치될 때 지정되어 관리되다가, 그 퍼블리셔의 마지막 앱이 삭제될 때 자동으로 사라진다.
  * Publisher Cache Folder 안에 데이터를 관리하고 버저닝하는 책임은 여러분에게 있다.
  * Publisher Cache 폴더는 SD 카드 안에 위치할 수도 있다.

Publisher Cache Folders를 구현하는 것은 매우 쉽다. 아래의 예제에서 두 개의 서로 다른 앱이 Publisher Cache Folders에 있는 하나의 파일을 쓰고, 읽는 것을 보여줄 것이다.

이것을 위한 첫번째 단계는 각 앱의 응용프로그램 manifest(Package.appxmanifest파일)에서 Publisher Cache Folders를 이용할 것이라고 선언하는 것이다. 필자가 이 내용을 정리하고 있는 시점에서는 아직 GUI로 된 설정변경을 지원하고 있지 않아 텍스트 편집 모드로 수정을 해야했다.

```xml
<Extensions>
  <Extension Category="windows.publisherCacheFolders"> 	
    <PublisherCacheFolders > 
      <Folder Name="CommonFolder"/> 
    </PublisherCacheFolders> 
  </Extension> 
<Extensions>
```

앱1에서 그 폴더에 파일을 쓰는 코드는 다음과 같을 것이다.

```cs
async void WriteToPublisherFolder(string content) 
{ 
    StorageFolder folder = Windows.Storage.ApplicationData.Current
                           .GetPublisherCacheFolder("CommonFolder"); 
    StorageFile file = await folder
                       .CreateFileAsync("SharedFile.txt", CreationCollisionOption.OpenIfExists);
    await FileIO.WriteTextAsync(file, content); 
}
```

앱2에서 그 폴더로부터 어떤 파일을 읽는 코드는 다음과 같을 것이다.

```cs
async string ReadFromSharedFolder() 
{ 
    StorageFolder folder = Windows.Storage.ApplicationData.Current
                           .GetPublisherCacheFolder("CommonFolder"); 
    StorageFile file = await folder.GetFileAsync("SharedFile.txt"); 
    return await FileIO.ReadTextAsync(file); 
}
```

## 마무리

끝으로 내용을 정리해 보면, 위 내용은 아래 두 API를 활용하는 방법에 대한 것이라고 단순화할 수 있다.

* Windows.System.Launcher
	* 특정앱을 연다.
	* 결과를 반환받기 위해 특정앱을 띄운다.
	* 임의의 데이터를 전달한다.
	* 파일을 전달한다.
	
* Windows.ApplicationModel.AppServices
	* 다른 앱들에게 서비스를 제공한다.
	* 다른 앱들이 제공하는 서비스를 소비한다. 

그리고 이미 이들 API를 이용하고 있는 앱들이 꽤 있다. 이 앱들을 사용해보고, 어떤 식으로 이 API들을 활용하면 좋을지 배울 수 있다.

* Cortana
* Office
* Interative Toasts
* Token Broker (Single Sign On)
* People/Contacts
* Photos
* Camera

모두에게 즐거운 윈도우10 앱개발이 되길!

