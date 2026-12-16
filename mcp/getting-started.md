---
description: ChatGPT(Codex) 앱과 Codex CLI, Claude 앱과 Claude Code CLI에 세일즈맵을 연결하는 방법입니다.
---

# 세일즈맵 연결하기

사용하는 앱의 탭을 선택하고 순서대로 진행하세요.

### 1. 앱에 세일즈맵 추가하기

{% tabs %}
{% tab title="Codex CLI · ChatGPT(Codex) 앱" %}
**추가 방법 선택:** [링크로 추가하기](#codex-add-by-link) · [앱에서 검색하기](#codex-app-search)

#### 링크로 추가하기 <a href="#codex-add-by-link" id="codex-add-by-link"></a>

[Salesmap 플러그인 바로가기](https://chatgpt.com/plugins/plugin_asdk_app_6afc2ae1327481918532999cd5c15fc1)를 엽니다. 로그인이 필요하면 연결에 사용할 ChatGPT 계정으로 로그인하세요.

**플러그인 설치**를 누릅니다.

<figure><img src="../.gitbook/assets/mcp-codex-directory-install.png" alt="Salesmap 공개 플러그인 페이지에서 플러그인 설치 버튼을 빨간 테두리로 표시. 다른 플러그인 목록은 제외"></figure>

#### 앱에서 검색하기 <a href="#codex-app-search" id="codex-app-search"></a>

앱 왼쪽의 **플러그인** 아이콘을 누르고 **공개** 탭을 선택합니다. 오른쪽 위 **플러그인 검색**에 `salesmap`을 입력하세요.

<figure><img src="../.gitbook/assets/mcp-codex-app-open-search.png" alt="앱의 플러그인 화면에서 1 플러그인 아이콘, 2 공개 탭, 3 검색창을 빨간 테두리로 표시. 설치된 다른 플러그인 목록은 가림 처리"></figure>

검색 결과에서 게시자가 **주식회사 세일즈맵**인 **Salesmap**을 확인하고, 오른쪽 **＋**를 누릅니다.

<figure><img src="../.gitbook/assets/mcp-codex-app-search-add.png" alt="salesmap 검색 결과에서 1 검색어, 2 Salesmap 오른쪽 추가 버튼을 빨간 테두리로 표시"></figure>

세일즈맵 화면이 열리면 아래 **2. 세일즈맵에 로그인하기**로 이어서 진행하세요.

같은 ChatGPT 계정으로 로그인한 Codex CLI에서도 사용할 수 있습니다.
{% endtab %}
{% tab title="Claude 앱 · Claude Code CLI" %}
**추가 방법 선택:** [링크로 추가하기](#claude-add-by-link) · [앱에서 검색하기](#claude-app-search)

#### 링크로 추가하기 <a href="#claude-add-by-link" id="claude-add-by-link"></a>

[Salesmap 커넥터 바로가기](https://claude.ai/directory/salesmap)를 엽니다. Claude 로그인이 필요하면 연결에 사용할 Claude 계정으로 로그인하세요.

**Claude에 연결**을 누릅니다.

<figure><img src="../.gitbook/assets/mcp-claude-directory-connect.png" alt="Salesmap 공개 커넥터 화면에서 Claude에 연결 버튼을 빨간 테두리로 표시"></figure>

#### 앱에서 검색하기 <a href="#claude-app-search" id="claude-app-search"></a>

Claude 앱 왼쪽의 **플러그인**을 누르고 검색창에 `salesmap`을 입력합니다.

**추가할 수 있는 항목**에서 제작자가 **주식회사 세일즈맵**인 **Salesmap** 커넥터를 선택하세요.

<figure><img src="../.gitbook/assets/mcp-claude-app-search.png" alt="Claude 앱에서 1 플러그인 메뉴, 2 salesmap 검색창, 3 추가할 수 있는 항목의 Salesmap 커넥터를 빨간 테두리로 표시. 개인 스킬과 대화 목록은 가림 처리"></figure>

Salesmap 상세 화면 오른쪽 위의 **추가**를 누릅니다.

<figure><img src="../.gitbook/assets/mcp-claude-app-add.png" alt="Claude의 Salesmap 상세 화면에서 오른쪽 위 추가 버튼을 빨간 테두리로 표시. 개인 대화 목록은 가림 처리"></figure>

세일즈맵 로그인 화면이 열리면 아래 **2. 세일즈맵에 로그인하기**로 이어서 진행하세요.

같은 Claude 계정으로 로그인한 Claude Code CLI에서도 사용할 수 있습니다. `/mcp`를 입력해 Salesmap 연결을 확인하세요.
{% endtab %}
{% endtabs %}

### 2. 세일즈맵에 로그인하기

**로그인하기**

로그인 화면이 나오면 Google 계정으로 로그인하거나 이메일을 입력하고 **시작하기**를 누릅니다. 이미 로그인되어 있다면 워크스페이스 선택으로 이어서 진행하세요.

<figure><img src="../.gitbook/assets/mcp-salesmap-login.png" alt="Google 계정 또는 이메일로 로그인하는 세일즈맵 화면"></figure>

**워크스페이스 선택하기**

연결할 워크스페이스를 고르고 **워크스페이스 선택**을 누릅니다. 화면 아래의 로그인 계정도 확인하세요.

다른 계정으로 로그인하려면 **다른 계정으로 연결**을 누릅니다. 이때 해당 브라우저의 세일즈맵에서 로그아웃됩니다.

<figure><img src="../.gitbook/assets/mcp-workspace-select.png" alt="첫 번째 워크스페이스가 선택된 예시. 1 목록에서 하나 선택, 2 워크스페이스 선택 버튼 순서를 표시. 이름과 계정은 가림 처리"></figure>

**권한 선택하기**

워크스페이스를 다시 확인합니다. 다른 워크스페이스를 고르려면 옆의 **변경**을 누릅니다.

- **조회만**: 데이터를 찾아보고 싶을 때 선택합니다.
- **조회 및 변경**: 데이터를 만들거나 수정·삭제할 때 선택합니다.

권한을 선택하고 **연결**을 누릅니다. ‘조회 및 변경’을 허용해도 세일즈맵에서 조회 권한만 있으면 조회만 할 수 있습니다.

<figure><img src="../.gitbook/assets/mcp-consent.png" alt="1 조회만과 조회 및 변경 중 하나를 선택하는 영역, 2 연결 버튼을 표시. 이름과 계정은 가림 처리"></figure>

연결하는 앱에 따라 화면 상단에 표시되는 이름이 달라집니다.

### 3. 연결 확인하기

{% tabs %}
{% tab title="Codex CLI · ChatGPT(Codex) 앱" %}
링크로 추가했다면 플러그인 페이지의 **채팅에서 사용해 보기**를 누릅니다. Salesmap이 선택된 대화 입력 화면에서 미리 입력된 예시 질문을 아래 요청으로 바꿔 보내세요.

<figure><img src="../.gitbook/assets/mcp-codex-directory-installed.png" alt="Salesmap 설치 후 공개 플러그인 페이지에서 채팅에서 사용해 보기 버튼을 빨간 테두리로 표시. 다른 플러그인 목록은 제외"></figure>

앱에서 추가했다면 앱의 대화 입력창에 아래 요청을 입력합니다.

Codex CLI에서는 같은 ChatGPT 계정으로 로그인한 뒤 `/mcp verbose`를 입력해 `salesmap` 도구가 표시되는지 확인합니다. 확인을 마치면 아래 요청을 입력하세요.
{% endtab %}
{% tab title="Claude 앱 · Claude Code CLI" %}
연결을 마치면 사용하던 Claude 앱이나 Claude Code CLI로 돌아가 아래 요청을 입력합니다.
{% endtab %}
{% endtabs %}

> 지금 연결된 세일즈맵 계정과 워크스페이스를 알려줘.

답변에 나온 계정과 워크스페이스가 맞는지 확인하세요.

### 새 도구가 보이지 않거나 연결이 실패할 때

- **도구 목록이 갱신되지 않아요.** 자체 MCP 클라이언트를 개발한다면, 서버가 `tools.listChanged: true`를 알린 연결에서 `subscriptions/listen`을 구독하세요. `notifications/tools/list_changed`를 받으면 `tools/list`로 목록을 다시 조회합니다. 이전 프로토콜 연결(`tools.listChanged: false`)이나 알림을 지원하지 않는 클라이언트에서는 목록을 직접 다시 조회해야 합니다. 사용 중인 앱에서 새 도구가 보이지 않으면 세일즈맵 연결을 다시 열어 보세요. 알림을 받아도 기존 대화에 새 도구가 바로 표시된다는 보장은 없습니다.
- **브라우저에서 직접 연결할 때 HTTP `403`이 나와요.** `/mcp` 요청에 `Origin` 헤더가 있으면, MCP 서버 또는 세일즈맵 인증 서버의 호스트와 일치하지 않는 요청은 토큰 검사 전에 거절됩니다. `Origin`이 없는 서버 간 요청에도 기존 OAuth 인증과 권한 확인은 그대로 적용됩니다.

연결에 문제가 있으면 세일즈맵 [채널톡](https://salesmap.channel.io/home)으로 문의해 주세요.
