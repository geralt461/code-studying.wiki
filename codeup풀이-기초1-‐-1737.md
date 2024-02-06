**1731 : 특수 서식 문자 출력하기**

시간 제한: 1 Sec  메모리 제한: 128 MB
제출: 8894  해결: 4034

다음 문장을 출력하시오.

special characters
[\n,\",\\] is very important.

**출력**

해당 문장을 출력한다.

역 슬래시(＼) 는 원(₩) 기호는 같습니다.

한글 글꼴을 사용하는 우리 나라에서는 역슬래시(＼) 키를 누르면 원(₩) 기호가 출력됩니다.

즉, 출력되는 문장의 역슬래시 자리에 원 기호를 사용하시면 됩니다.

**출력 예시**

special characters
[\n,\",\\] is very important.

**해답**

print("special characters")
print("[\\n,\\\",\\\] is very important.")


이 문제에서는 다음 내용을 얻어갈 수 있다.

**"문자열에서 특수 기호를 어떻게 집어넣는가?"**


문자열을 사용할 때, 해당 문자열 내부에 ', ", \ 등의 특수문자 자체를 넣어야 하는 경우가 있다.

"mintchocolate is delicious." he said. 와 같은 문장을 사용할 때 그렇다. 이 때, 해당 문자열을 "" 로 감쌀 경우 구문 에러가 발생하게 된다.
(왜 발생하지...?)

이때 "를 \와 함께 사용할 경우, 이를 방지할 수 있다.

사용하고자 하는 특수 문자 앞에 \를 적어주면 특수문자 그 자체가 출력된다.

ex) opinion = "\"mintchocolate is delicious.\" he said.

-> "mintchocolate is delicious." he said.


이를 응용하여 \', \", \\ 등으로 ', ", \ 자체를 무사히 출력할 수 있다.