>작성자: 나상현
<br/>HTTPS 통신을 위한 SSL 인증서 발급(Certbot & Let's Encrypt)과 NginX를 통한 WAS(FastAPI) 연결 가이드입니다.

---

# 1️⃣ SSL 인증서, 왜 필요하고 어떻게 받을까요?

### ✅ 개요
요즘 웹사이트 주소를 보면 `http://` 대신 `https://`로 시작하는 것을 흔히 볼 수 있습니다. 여기서 `s`는 Secure(보안)를 의미하며, 웹 통신이 암호화되어 안전하게 이루어지고 있다는 것을 나타냅니다. 이 **HTTPS 통신을 가능하게 하는 핵심 요소가 바로 SSL/TLS 인증서**입니다.

SSL/TLS 인증서는 웹사이트와 사용자 간의 통신을 암호화하여 데이터가 중간에 가로채지거나 변조되는 것을 방지합니다. 또한, 사용자가 접속하려는 웹사이트가 위조되지 않고 **정확한 웹사이트임을 증명**하여 신뢰도를 높여줍니다.

이번 글에서는 무료 SSL/TLS 인증서를 발급해주는 **Let's Encrypt**와 이를 쉽게 설치하고 관리해주는 **Certbot**을 사용하여 인증서를 발급받는 방법을 알아보겠습니다.

<br/>

### ⚖️ Let's Encrypt와 Certbot, 왜 사용할까요?

* **무료**: Let's Encrypt는 SSL/TLS 인증서를 무료로 제공합니다. 과거에는 유료 인증서가 일반적이었지만, Let's Encrypt 덕분에 모든 웹사이트가 HTTPS를 쉽게 적용할 수 있게 되었습니다.
* **자동화**: Certbot은 Let's Encrypt 인증서 발급부터 웹 서버(NginX, Apache 등) 설정, 그리고 주기적인 갱신까지 모든 과정을 자동화해줍니다.
* **보편성**: Let's Encrypt는 현재 전 세계에서 가장 많이 사용되는 SSL/TLS 인증 기관 중 하나입니다.

<br/>

## 🛠 SSL 인증서 발급 및 설치 방법 (Certbot & Let's Encrypt)

웹 서버로 NginX를 사용하는 환경을 기준으로 설명합니다.

**사전 준비:**
1.  **DNS 설정 확인:** 여러분의 도메인(저희 도메인인 `ddalkkak.p-e.kr`을 예시로 하겠습니다)이 서버의 Public IP 주소로 제대로 연결되어 있는지 확인해야 합니다.
    ```bash
    dig ddalkkak.p-e.kr +short
    # → 64.110.101.98 (여러분의 서버 IP 주소여야 합니다)
    ```
2.  **방화벽 설정:** 웹 통신에 필요한 80번(HTTP)과 443번(HTTPS) 포트를 열어주어야 합니다.
    ```bash
    sudo ufw allow 80/tcp
    sudo ufw allow 443/tcp
    sudo ufw reload
    ```

**단계:**

1.  **Certbot & Nginx 설치:**
    ```bash
    sudo apt update
    sudo apt install certbot python3-certbot-nginx -y
    ```
    이 명령은 Certbot과 NginX 연동을 위한 플러그인을 설치합니다.
2.  **SSL 인증서 발급:** Certbot이 NginX 설정을 자동으로 분석하여 인증서를 발급하고 HTTPS 설정을 적용합니다.
    ```bash
    sudo certbot --nginx -d ddalkkak.p-e.kr
    ```
    명령 실행 중 이메일 주소 입력, 약관 동의, 그리고 HTTP 트래픽을 HTTPS로 리다이렉트할지 여부를 묻는 메시지가 나타날 수 있습니다. 보통 리다이렉트를 선택하는 것이 좋습니다.
    성공적으로 발급되면 인증서 파일은 다음 위치에 저장됩니다.
    * **인증서 위치:**
        * `/etc/letsencrypt/live/ddalkkak.p-e.kr/fullchain.pem` (전체 체인 인증서)
        * `/etc/letsencrypt/live/ddalkkak.p-e.kr/privkey.pem` (개인 키)
3.  **자동 갱신 테스트:** Let's Encrypt 인증서는 90일마다 갱신해야 합니다. Certbot은 이를 자동으로 처리하는데, 제대로 작동하는지 테스트해볼 수 있습니다.
    ```bash
    sudo certbot renew --dry-run
    ```
    이 명령은 실제로 갱신하지 않고 갱신 절차를 시뮬레이션합니다. 오류 메시지 없이 `Congratulations`와 같은 메시지가 보이면 자동 갱신이 잘 설정되어 있는 것입니다.

---

# 2️⃣ NginX를 통한 WAS(FastAPI) 연결 및 HTTPS 설정

### ✅ 개요
SSL 인증서 발급이 완료되었다면, 이제 **NginX를 리버스 프록시(Reverse Proxy)로 설정**하여 사용자의 HTTPS 요청을 받아 내부 WAS(Web Application Server, 여기서는 FastAPI)로 안전하게 전달하는 과정을 수행해야 합니다. NginX는 고성능 웹 서버이자 리버스 프록시로, 정적 파일 제공, 로드 밸런싱, 그리고 SSL/TLS 오프로딩(SSL 처리를 NginX가 담당) 등 다양한 기능을 수행할 수 있습니다.

우리는 NginX를 통해 다음 두 가지를 설정할 것입니다.
1.  **HTTP → HTTPS 자동 리다이렉트**: 사용자가 `http://`로 접속해도 자동으로 `https://`로 전환되도록 합니다.
2.  **HTTPS → WAS 연결**: NginX가 443번 포트로 들어오는 HTTPS 요청을 받아, 내부 8080번 포트에서 실행 중인 FastAPI 애플리케이션으로 안전하게 전달합니다.

<br/>

## 🛠 NginX 설정 및 WAS 연결 방법

**단계:**

1.  **NginX 설정 파일 생성/편집:** 여러분의 도메인에 대한 NginX 설정 파일을 생성하거나 편집합니다.
    ```bash
    sudo nano /etc/nginx/sites-available/ddalkkak.conf
    ```
    다음 내용을 해당 파일에 붙여넣습니다.
    ```nginx
    server {
        listen 80;
        server_name ddalkkak.p-e.kr;
        return 301 https://$host$request_uri; # HTTP 요청을 HTTPS로 리다이렉트
    }

    server {
        listen 443 ssl http2;
        server_name ddalkkak.p-e.kr;

        # Certbot으로 발급받은 SSL 인증서 경로 지정
        ssl_certificate       /etc/letsencrypt/live/ddalkkak.p-e.kr/fullchain.pem;
        ssl_certificate_key   /etc/letsencrypt/live/ddalkkak.p-e.kr/privkey.pem;
        ssl_protocols         TLSv1.2 TLSv1.3; # 최신 TLS 프로토콜 사용
        ssl_prefer_server_ciphers off; # 서버 암호화 방식 선호도 설정 (클라이언트 선호 방식 사용)

        location / {
            proxy_pass            [http://127.0.0.1:8080](http://127.0.0.1:8080); # WAS(FastAPI)가 8080 포트에서 실행 중
            proxy_set_header      Host                $host;
            proxy_set_header      X-Real-IP           $remote_addr;
            proxy_set_header      X-Forwarded-For     $proxy_add_x_forwarded_for;
            proxy_set_header      X-Forwarded-Proto   $scheme;
            proxy_read_timeout 900; # WAS 응답 대기 시간 설정 (필요시 조정)
        }
    }
    ```
    * `listen 80`: HTTP(80번 포트) 요청을 처리하는 블록입니다. 모든 HTTP 요청을 HTTPS로 **301 리다이렉트(영구 이동)**시킵니다.
    * `listen 443 ssl http2`: HTTPS(443번 포트) 요청을 처리하는 블록입니다. `ssl`은 SSL/TLS를 사용한다는 의미이며, `http2`는 HTTP/2 프로토콜을 사용한다는 의미입니다(성능 향상).
    * `ssl_certificate`, `ssl_certificate_key`: Certbot이 발급한 인증서 파일의 경로를 지정합니다.
    * `location /`: 모든 요청(`/`)에 대해 리버스 프록시 설정을 적용합니다.
    * `proxy_pass http://127.0.0.1:8080`: 사용자의 요청을 WAS(FastAPI)가 실행 중인 `127.0.0.1:8080`으로 전달합니다.
    * `proxy_set_header`: WAS가 클라이언트의 실제 IP 주소, 호스트명, 프로토콜 등을 알 수 있도록 헤더 정보를 설정합니다.
2.  **사이트 활성화 및 NginX 적용:**
    ```bash
    sudo ln -s /etc/nginx/sites-available/ddalkkak.conf /etc/nginx/sites-enabled/
    sudo nginx -t
    sudo systemctl reload nginx
    ```
    * `ln -s`: `sites-available`에 있는 설정 파일을 `sites-enabled`로 심볼릭 링크하여 활성화합니다.
    * `nginx -t`: NginX 설정 파일에 문법 오류가 없는지 테스트합니다. 오류가 없으면 `syntax is ok` 메시지가 나옵니다.
    * `systemctl reload nginx`: 변경된 NginX 설정을 다시 로드하여 적용합니다. (서비스를 재시작하는 것보다 안전합니다.)

### 3. FastAPI 서버 실행 (WAS)

NginX가 트래픽을 전달해줄 대상인 FastAPI 애플리케이션은 8080번 포트에서 실행되어야 합니다.

**FastAPI 서버 실행 방법 예시:**

* **1) uvicorn CLI 방식:**
    ```bash
    uvicorn backend.service:app \
        --host 127.0.0.1 \
        --port 8080 \
        --workers 1
    ```
* **2) python -m 방식 (환경 변수 사용):**
    ```bash
    export PORT=8080
    python -m backend.service
    ```
    실제 서비스 환경에서는 `nohup`이나 `systemd`를 이용해 백그라운드에서 실행하고 관리하는 것이 좋습니다.

### 4. 최종 상태 점검

모든 설정이 올바르게 적용되었는지 확인합니다.

* **내부 WAS 동작 확인:**
    ```bash
    curl -I 127.0.0.1:8080
    ```
    이 명령은 WAS(FastAPI)가 로컬 8080 포트에서 제대로 응답하는지 확인합니다.
* **브라우저 테스트:**
    * 웹 브라우저를 열고 `http://ddalkkak.p-e.kr`로 접속합니다.
    * 정상적으로 설정되었다면 자동으로 `https://ddalkkak.p-e.kr`로 리다이렉트되어야 하며, 주소창에 **자물쇠(`🔒`) 아이콘**이 표시되어야 합니다.
* `certbot` 으로 인증서 설치를 확인하는 방법!
    * `sudo certbot certificates` 를 통해 현재 서버에 연결된 모든 도메인을 확인한다 (현재 제 개인 도메인도 함께 인증을 걸어둬서 마스킹했습니다)
    <img width="399" alt="image" src="https://github.com/user-attachments/assets/63137fc5-db9c-4c1b-a480-6536650d62d9" />
    

---

**요약:**

* **DNS 설정 및 방화벽에서 80/443 포트 개방**을 통해 웹 접근 준비를 마칩니다.
* **Certbot을 설치**하고 여러분의 **도메인에 대한 SSL 인증서를 발급**합니다.
* **NginX 설정**을 통해 HTTP 요청은 HTTPS로 **자동 리다이렉트**하고, HTTPS 요청은 **FastAPI(8080 포트)로 전달**하도록 구성합니다.
* **FastAPI 서버를 8080 포트에서 실행**하여 NginX의 리버스 프록시 대상이 되도록 합니다.
* NginX 설정을 적용하고 **정상 작동하는지 최종 확인**합니다.
* **Certbot 자동 갱신 기능**이 잘 작동하는지 주기적으로 확인하여 인증서 만료를 방지합니다.

이 가이드가 여러분의 FastAPI 애플리케이션을 안전하고 신뢰할 수 있는 HTTPS 환경으로 배포하는 데 도움이 되기를 바랍니다. 궁금한 점이 있다면 언제든 질문해주세요!