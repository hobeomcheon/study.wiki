# __문자열 바꾸기__
<br/>
<pre>
BufferedReader in = new BufferedReader(new InputStreamReader(System.in));
</pre>
<br/>
* System.in : 키보드와 같은 사용자로부터 입력 받는 표준 입력 스트림 객체<br/>
* InputStreamReader : 인자로 InputStream을 취해서, Reader 스트림 형태로 변환, 변환 시 문자열 인코딩을 줄 수도 있다.<br/>
   (Reader 스트림 -> 데이터를 character 단위로 처리. InputStream -> 데이터를 byte 단위로 처리.)<br/>
* BufferedReader : 인자로 취한 Reader스트림에 버퍼링 기능을 추가한 입력 스트림 클래스.<br/>
                   버퍼를 둠으로서, 파일, 네트워크와 같은 물리적인 장치에서 데이터를 사용자가 요청 할 때마다 매번 읽어오는 것보단 
                   일정량 사이즈로 한번에 읽어온 후 버퍼에 보관 그리고 사용자가 요구 시 버퍼에서 읽어옴.
                   (속도를 향상 시키고, 시간의 부하를 줄일 수 있다.)
<br/>
<br/>
<hr/>
<pre>
package sss;

	import java.io.BufferedReader;
	import java.io.IOException;
	import java.io.InputStreamReader;

	public class sfss {
	 public static void main(String[] args)throws IOException {
	  // TODO Auto-generated method stub
	  System.out.print("바꿀문자 입력 : ");
	  BufferedReader in = new BufferedReader(new InputStreamReader(System.in)); //문자를 버퍼로
	  
	  char[] ch = in.readLine().toCharArray();//배열로 저장
	  
	 
	  System.out.print("바뀐문자열 : ");
	 
	  
	    for(int i = ch.length-1;  i >= 0; i--) {
	    
	    System.out.print(ch[i]);
	   }
	 }
	}
</pre>

<hr/>
<br/>


출처 : http://cooablue.tistory.com/entry/Java-%EA%B3%BC%EC%A0%9C