# PWA 개요

## 1.1 Progressive Web Apps란 무엇인가?

### 1.1.1 정의

pwa가 제공하는 기능은 다음과 같다. Install on Homescreen, office accessibility, push notifications, get user location, access device camera, background sync

pwa는 일반적인 웹 기술로 구현된 Web App에 위와 같이 몇가지 주요한 특징적인 기능을 추가로 제공함으로써 사용자가 Native Mobile App의 느낌을 받을 수 있도록 합니다. 

여기서 progressive는 어떤 의미를 가질까요?

PWA가 만들어질 때 Web App에 PWA의 주요 기능들이 점진적으로 적용되면서 Web App을 향상시킨다는 뜻입니다. 

PWA라고 해서 항상 PWA가 제공하는 모든 기능이 들어가야 하는 것은 아닙니다. 상황에 따라 필요한 일부 기능만 구현하여도 PWA라고 할 수 있습니다. 또한 필요에 따라 기능을 점진적으로(Progressieely)하게 추가해 나가면 됩니다. 과거에는 이러한 기능들 대부분이 Web Application에서 지원되지 않았지만, 최근에는 많은 browser에서 다양한 기능들을 지원하기 때문에 PWA의 적용 가능성과 활용도가 높아지고 있습니다. 

PWA 설계원칙: 많은 browser에서 PWA의 주요 기능들을 지원하고 있지만, 구형 browser 또는 아직 그러한 기능들을 지원하지 않는 브라우저에서도 web page가 정상적으로 작동되도록 PWA가 만들어져야 합니다. 

정상 작동이라 함은 PWA의 기능이 지원되지 않더라도 error가 발생하지 않도록 하거나 대체 기능이 작동하도록 app을 설계하는 것을 의미합니다. 

PWA라는 용어는 2015년도에 최초로 사용하기 시작했고 2016년이후 빠른 속도로 관심도가 증가해 온것을 볼 수 있습니다. 

### 1.1.2 PWA로 만들어진 Site

Instagram, Twitter Lite, CNN, Washington Post, Forbes, Starbucks, Uber, Alibaba, AliExpress, Expedia, Trivago, Tinder 등 전세계 많은 유명 기업들이 이미 자사의 사이트에 PWA 기술 적용을 완료했으며, 현재도 많은 회사들이 PWA 구축 작업을 진행중에 있습니다.

### 1.1.3 PWA의 사용 목적

- 필요에 따라 적절한 상황에서 Web Data Caching 기능을 사용하여 웹 화면이 빠르게 loading되어야합니다.
- loading 이후에도 각 기능이 사용자의 요청에 빠르게 응답해야합니다.
- Offline 기능을 제공해야 합니다. (Offline 기능: 인터넷이 연결되어 있지 않은 상태에서도 web page의 내용을 볼 수 있는 기능)
- 사용자에게 Native Mobile App의 주요 기능 (카메라, 위치 정보 지원등)을 제공할 수 있으며, 사용자가 App을 사용하고 있지 않은 상황에서도 background에서 Push Notifications등의 기능을 제공해서 특정 상황에 사용자가 App으로 다시 돌아와서 우리의 App을 자주 사용하도록 해야한다. 이는 기업 입장에서는 마케팅 성과를 높여주는 역할을 한다.

### 1.1.4 Native Mobile Apps와의 비교 (PWA의 장점)

- Native App과 Mobile Web의 사용률을 비교한 통계 자료를 보면 Native App의 사용률이 Mobile App에 비해 6.7배 높습니다. Native App의 사용률이 높은 주요 원인은 Native App에서는 일반적인 Web App이 제공하지 않는 여러 기능들을 제공하기 때문일 것입니다.
- PWA가 그러한 기능들을 제공한다면 Web App의 사용 비율을 높일 수 있을 것입니다.
- PWA는 web page내에서 home screen icon 추가 기능을 제공하기 때문에 App store에 접속 없이 새로운 App을 설치할 수 있는 편의성을 제공해 준다. 또한 웹 서핑 도중 자연스럽게 App에 대한 노출도를 높임으로써 새로운 App의 설치 가능성을 높여준다.
- PWA는 높은 사용시간을 장점으로 가지는 Native App의 사용자와 Mobile App의 넓은 사용자 층을 모두 흡수할 수 있다.
- 이와 같이 PWA는 Native App과 Traditional Web App의 장점을 모두 지닌다.

## 1.2 PWA에 사용되는 핵심 기술

### 1.2.1 Manifest

Homescreen에 icon을 생성하는 기능을 제공함으로써 App store를 통하지 않고도 web app을 install하게 해줍니다.

### 1.2.2 Service Workers

- Service Worker는 클라이언트의 브라우저에 설치되며 background process로 동작하는 script code입니다. 이는 네트워크 request를 가로채는 proxy로 작동하기 때문에 web app에 다양하고 유용한 기능을 제공해 줍니다.
- Service Worker는 background process에서 실행되는 javascript 이므로 App이 종료된 상태에서도 작동하며 Service Worker에서 Caching을 통해 Offline Access 기능을 제공합니다.

### 1.2.3 Responsive Design

web page 속도 및 기능, 사용자 편의성 증대를 위해 다양한 Devices에서 반응형 Layout을 제공하도록 반응형 디자인 기술이 사용됩니다. 

### 1.2.4 Background Sync

- Background Sync를 통해 인터넷이 끊긴 상태에서 발생하는 User Request를 저장했다가 인터넷이 활성화되면 해당 요청을 전송하는 기능을 제공한다.

### 1.2.5 Push Notifications

- App이 닫힌 상태에서도 Push Notification을 수신할 수 있다.

### 1.2.6 Medai API

- Device camera와 Device Microphone에 접근 가능하게 해준다.

### 1.2.7 Geolocation API

- User Location 정보에 접근 가능하게 해줍니다.

## 1.3 Web Framework (React, Vue, Angular)와 Progressive Web Apps

### 1.3.1 SPA와 PWA

요즘 최신 Web 기술 trend는 SPA라는 말을 많이 들어보셨을 것입니다. SPA는 Single Page Application의 약어이며, 말그대로 하나의 page로 구성되는 Application을 의미합니다. 여기서 하나의 page라는 것은 하나의 html page를 의미합니다. 과거의 web app 에는 각 페이지 마다 각각의 html file이 존재했던 것과 다르게 SPA는 하나의 대표 html file를 기반으로 여러 view를 보여주면서 전체 app이 작동하도록 설계된 web app입니다. SPA에서는 App을 single page 구조로 구성함으로써 file및 code 구조를 단순화하면서도 효율성을 높였으며 기능 control은 더욱 편해지고 빠른 loading속도를 보여줍니다. 

SPA는 web app의 종류이며 PWA는 web app에 들어가는 기능이라고 이해하면 됩니다. SPA에 PWA의 기능을 적용할 수 있는 것입니다. React ,Vue, Angular에서 PWA기술을 적용할 수 있습니다. Traditional Web App도 PWA가 될 수 있고 SPA도 PWA가 될 수 있습니다.

### 1.3.2 React, Angular, Vue 에서의 PWA

PWA가 인기가 높아짐에 따라 최신 Web Framework에서도 PWA를 기본 기능으로 지원하는 경우가 많아지고 있다. PWA의 핵심 기능은 manifest file 과 service worker가 담당하게 되는데 SPA에서는 기본 project생성시 이 두개의 file을 default로 제공하기도 합니다. 

- React: CRA라는 도구를 사용하면 manifest file을 볼 수 있으며, service worker file은 감추어져 있습니다. 이 project에 eject와 빌드 명령어를 실행하면 service worker 파일에 접근할 수 있게 됩니다. 개발자는 이런 방법으로 manifest와 service worker에 접근해서 그 파일들의 설정을 변경하거나 customizing 하면 됩니다.
- Angular: Angular에서는 PWA작업을 도와주는 package를 사용할 수 있습니다. 예를 들어 angular-cli.json의 apps configuration에 serviceWorker key를 추가하고 값을 true로 설정한 후 @angular/service-worker package를 설치해주면 service worker와 manifest file이 자동으로 생성됩니다. Angular역시 manifest file 과 service worker를 각 app에 맞게 조작하면 됩니다.
- Vue: Vue에서는 Vue init명령어로 프로젝트를 만들고 나서 npm install 명령어를 실행하면 PWA기능을 제공하는 기본 module이 설치됩니다. 이렇게 만들어진 default project에는 manifest file도 보이고, service workder도 만들어져 있습니다.

이와 같이 최신 Web Framework들은 기본적으로 기본 프로젝트 생성시 PWA기능이 내장된 상태로 만들어지거나 그와 비슷한 기능을 하는 패키지를 제공하기 때문에 PWA가 적용된 SPA를 만들기 매우 편리합니다. 유일하게 해야할 일은 service worker와 같은 manifest 관련 file을 찾아서 설정을 변경하고, 필요에 따라 customize하거나 workbox같은 tool과 연계되도록 설정하는 것입니다. (Workbox는 PWA build를 도와주는 tool)