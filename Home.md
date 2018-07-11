# Kiwi 형태소 분석기 위키

## C API
### 전역 함수
**`int kiwi_version();`**

현재 사용하는 Kiwi의 버전을 반환합니다.

**`const char* kiwi_error();`**

최근 발생한 오류를 반환합니다.

### Kiwi 인스턴시 생성 및 관리
**`PKIWI kiwi_init(const char* modelPath, int maxCache, int numThread);`**

Kiwi 인스턴스를 생성합니다. 반환된 PKIWI값은 Kiwi 인스턴스의 핸들입니다.
* modelPath: 모델 파일의 경로를 지정합니다. ""를 주면 현재 프로그램의 실행 경로에서 모델 파일을 찾습니다.
* maxCache: 성능 향상을 위해 사용할 결과 캐시의 크기를 설정합니다.
-1을 입력시 사용가능한 메모리 한도 내에서 최대한으로 캐시를 사용합니다. **-1로 설정했을때에는 메모리 사용량이 계속 증가할 수 있으므로 상황에 따라서 `kiwi_clearCache`를 호출하여 캐시를 비워 메모리 사용량을 줄일 수 있습니다.**
* numThread: 형태소 분석시 동시에 작업을 진행할 thread의 개수를 지정합니다.
1을 입력시 단일 스레드로 작동하며, 0을 입력하면 현재 환경에서 사용가능한 CPU 코어 개수에 맞춰 멀티스레딩을 진행합니다.

**`int kiwi_loadUserDict(PKIWI handle, const char* dictPath);`**

사용자 정의 사전 파일을 읽어옵니다. 성공 시 0, 오류 발생시 0이 아닌 값을 반환합니다.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.
* dictPath: 사용자 정의 사전 파일의 경로를 지정합니다.

**`int kiwi_prepare(PKIWI handle);`**

형태소 분석기 가동을 준비합니다. 성공 시 0, 오류 발생시 0이 아닌 값을 반환합니다. 이 함수가 호출된 뒤에는 사용자 정의 사전 파일을 추가로 읽어올 수 없습니다.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.

**`int kiwi_clearCache(PKIWI handle);`**

결과 파일 캐시를 비워서 메모리를 반환합니다. 성공 시 0, 오류 발생시 0이 아닌 값을 반환합니다.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.

**`int kiwi_close(PKIWI handle);`**

kiwi_init으로 생성된 Kiwi 인스턴스를 닫고, 모든 메모리를 반환합니다. 이 함수를 호출하지 않을 경우 메모리 누수가 발생하니, 작업이 종료되면 `kiwi_close`를 꼭 호출하십시오.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.

### 형태소 분석 및 분석 결과 가져오기
**`PKIWIRESULT kiwi_analyze(PKIWI handle, const char* text, int topN);`**

UTF-8 텍스트를 가지고 형태소 분석을 진행합니다. 성공시 NULL이 아닌 PKIWIRESULT 핸들 값을, 오류 발생시 NULL을 반환합니다. 오류의 원인에 대해서는 `kiwi_error`를 호출하여 확인할 수 있습니다. 성공시 PKIWIRESULT 핸들은 사용이 다 끝나면 `kiwiResult_close`를 호출하여 닫아야 메모리 누수가 발생하지 않습니다.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.
* text: 형태소 분석할 텍스트를 입력합니다. **입력할 텍스트는 반드시 UTF-8로 인코딩되어 있어야 하며, 널 종료 문자열이어야 합니다.** 
* topN: 분석 결과를 상위 몇 개까지 출력할지 입력합니다. 이 값은 0이나 음수일 수 없습니다.

**`PKIWIRESULT kiwi_analyzeW(PKIWI handle, const wchar_t* text, int topN);`**

UTF-16 텍스트(wide string)를 가지고 형태소 분석을 진행합니다. 성공시 NULL이 아닌 PKIWIRESULT 핸들 값을, 오류 발생시 NULL을 반환합니다. 오류의 원인에 대해서는 `kiwi_error`를 호출하여 확인할 수 있습니다. 성공시 PKIWIRESULT 핸들은 사용이 다 끝나면 `kiwiResult_close`를 호출하여 닫아야 메모리 누수가 발생하지 않습니다.
* handle: kiwi_init에서 생성된 Kiwi 인스턴스의 핸들을 입력합니다.
* text: 형태소 분석할 텍스트를 입력합니다. **입력할 텍스트는 반드시 UTF-16로 인코딩되어 있어야 하며, 널 종료 문자열이어야 합니다.** 
* topN: 분석 결과를 상위 몇 개까지 출력할지 입력합니다. 이 값은 0이나 음수일 수 없습니다.


**`int kiwiResult_getSize(PKIWIRESULT result);`**

형태소 분석 결과의 후보 개수를 반환합니다. 이 값은 `kiwi_analyze`에서 지정한 topN과 같거가 그보다 작을 수 있습니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.

**`float kiwiResult_getProb(PKIWIRESULT result, int index);`**

형태소 분석 결과 후보의 로그 우도 값을 반환합니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.

**`int kiwiResult_getWordNum(PKIWIRESULT result, int index);`**

형태소 분석 결과 후보의 형태소 개수를 반환합니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.

**`const char* kiwiResult_getWordForm(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소를 UTF-8 형태로 반환합니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.

**`const char* kiwiResult_getWordTag(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소의 품사 태그를 UTF-8 형태로 반환합니다. 품사 태그는 세종 품사 태그를 따릅니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.


**`const wchar_t* kiwiResult_getWordFormW(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소를 UTF-16 형태로 반환합니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.


**`const wchar_t* kiwiResult_getWordTagW(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소의 품사 태그를 UTF-16 형태로 반환합니다. 품사 태그는 세종 품사 태그를 따릅니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다. 인덱스 0이 가장 가능성이 높은 후보이며, 차례로 index 값이 커질수록 가능성이 낮은 후보입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.


**`int kiwiResult_getWordPosition(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소의 원래 텍스트에서의 위치를 반환합니다. 위치는 바이트 단위가 아니라 글자 단위(UTF-16 기준)로 셉니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.


**`int kiwiResult_getWordLength(PKIWIRESULT result, int index, int num);`**

형태소 분석 결과 후보의 num번째 형태소의 원래 텍스트에서의 길이를 반환합니다. 길이는 바이트 단위가 아니라 글자 단위(UTF-16 기준)로 셉니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.
* index: 가능한 값은 [0, kiwiResult_getSize의 반환값-1]입니다.
* num: 가능한 값은 [0, kiwiResult_getWordNum의 반환값-1]입니다.


**`int kiwiResult_close(PKIWIRESULT result);`**

kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT의 사용이 끝나면 이 함수를 이용해 핸들을 닫아주어야 합니다.
* result: kiwi_analyze 혹은 kiwi_analyzeW에서 얻은 PKIWIRESULT 핸들을 입력합니다.

