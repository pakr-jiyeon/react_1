1 . REACT 설치하기

 - https://ko.legacy.reactjs.org/ : 시작할대 참조하는 react 라이브러리 사이트 입니다.
 - https://ko.legacy.reactjs.org/docs/create-a-new-react-app.html#create-react-app
   
npx create-react-app my-app
cd my-app
npm start

-Node.js : 다운로드 (v20.19.4(LTS))를 선택해서 다운로드하기
          https://nodejs.org/en/download
-Node.js : 확인방법 – 윈도우 버튼 검색 버튼 클릭 cdm 명령프롬프트 프로그램 선택

- C:\Users\별302-22>npm –v  -> 완료(설치완료됨)
  10.8.2
  npm –v 버전확인하기

- npm : 패키지를 설치하고 관리하는 명령어(자주쓰는 명렁어를 다운받아서 쓸 때 사용)
- npx : 패키지를 임시로 실행하는 도구(명령어를 다운받지 않고 온라인 상에서 실행)

- create-react-app 설치 
  npm install –g create-react-app

안될때는 버전 확인후(v20.19.4) - 제어판 – 프로그램 삭제 - node.js 삭제후 제부팅


npx create-react-app my-app
cd my-app
npm start

   npx create-react-app .



- node_modules : 프로젝트에서 사용하는 외부 라이브러리와 모듈이 들어있는 저장소

- public  폴더 : 이 폴더는 웹 애플리케이션의 루트 폴더입니다.(가장기본폴더) html 파일, 이미지파일, 
                파비콘 파일등 리소스 파일을 가지고 있는 폴더입니다.
- src 폴더 : 소스코드를 모든 포함하고 있는 폴더
- App.js : 이 파일은 리액트 애플리케이션의 최상위 컴포넌트인 “App” 컴퍼넌트를 정의 한 파일입니다.
- package.json : 프로젝트의 이름, 버전, 필요한 패키지를 스크립들등의 정보를 저장한 파일입니다. 

  node_modules 삭제후  ->  npm I


