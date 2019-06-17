1. REALGRID
* 프론트 - 앤드용 웹 그리드 컴포넌트
* RealGridJS : HTML 기반 Javascriptrt
* RealGrid + : Adobe Flash player 기반 ActionScript

2. CANVAS
* RealGridJS는 HTML5 Canvas 사용
* SVG vs CANVAS
* SVG나 DOM기반 그리드 컴퓨넌트에 비해 뛰어난 성능 

3. LICENSE
* 서버단위 라이선스 
* Evaluation, Developer, Enterprise
* 평가용(1개월), 개발용(유지보수기한), 운영용(제한없음)
* www.realgrid.com 에서 라이선스 

* demo.realgrid.com

 4. A6 RealGrid에 데이터 넣기
  
   ### 데이터행 배열 객체를 생성하고 데이터를 입력한다.
   var data = [
     {field1: "value1", field2:"value2"};
   ];
   ### setRow()함수로 LocalDataProvider에 원본 데이터를 입력한다.
       dataProvider.setRows(data);
   