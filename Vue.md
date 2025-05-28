# 1.Vue 처음시작(스케폴딩)


![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_01.png)

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_02.png)

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_03.png)

VUE에 v01를 생성

`cd vo01`: 작업 디렉토리를 v01폴더로 이동

`npm create vue@latest .` : 현재 디렉토리 .에 최신버전의 Vue프로젝트를 생성하는 명렁어

`Package name` : 패키지이름도 똑같이 v01

`npm(Node Packaged Manager)` : Node.js로 만들어진 모듈을 웹에서 받아서 관리해주는 프로그램

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_04.png)

프로젝트에 포함시킬 기능들을 선택하는 단계(v01에서는 아무것도 사용하지 않음)

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_05.png)

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_07.png)

`npm install` : 명령어를 입력하여  Vue프로젝트 **package.json**에 필요한 의존성 패키지들을 설치

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_08.png)

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_09.png)

145개의 패키지를 설치되었다는 결과

`npm run dev` : 로컬에서 개발 서버를 열겠다는 의미
`dev` : development

![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/Vue%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91/Vue_%EC%B2%98%EC%9D%8C%EC%8B%9C%EC%9E%91_10.png)

그럼 이렇게 화면을 확인이 가능


***

# 2.주요파일설명
## 2-1.package.json
![](https://github.com/leeleeseop/Vue/blob/git/WiKi/img/%EC%A3%BC%EC%9A%94%ED%8C%8C%EC%9D%BC%20%EC%84%A4%EB%AA%85/Vue_%EC%A3%BC%EC%9A%94%ED%8C%8C%EC%9D%BC%20%EC%84%A4%EB%AA%85_01.png)

**package.json** : 애플리케이션 정보나 의존성 모듈 정보 스크립트 명령어 정보들을 담고 있음.

**name** : 패키지 정보

**version** : 버전 정보

**private** : 공개 여부 

**type** : 모듈 타입

**dev** : npm run dev에 dev가 해당이 된고 vite가 실행, dev말고 aaa으로 바꾸면 npm run aaa로 해야한다

**devDependencies** : 개발 할 때 사용되는 개발 의존성 개발 디펜더시

**deoendencies** : vue버전은 "^3.4.29"

버전 앞에 ^표시는 caret(캐럿)이라고 부르며 가장 앞에 있는 숫자의 버전 중 가능한 최신 버전을 표시

# 3. Text Interpolation

" Mustache " 콧수염 구문 이중 중괄호를 사용하는 텍스트 보간

``` 
{{속성명}} 

<h1>페이지명:{{page}}</h1>
```

# 4. Directives(디렉티브)

v-text : v-text는 HTML 태그를 들을 HTML로 해석하지 않고 텍스트로 처리해서 보여준다.

```
<p v-text="test></p>
<!--아래와 같음-->
<p>{{test}}</p>
```

v-html : v-text와 달리 HTML태그들을 텍스트로 처리하지 않고 HTML을 해석하는 기능 

