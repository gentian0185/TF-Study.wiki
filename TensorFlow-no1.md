
TensorFlow 
	* 구글에서 나온 ML 오픈 소스
		* Tensor 라는 것들이 모여있는 것.

ML 에는 세가지 종류가 있음.
	* 타임테이블에 대한 데이터 셋이 수많은 구역에 해당하는 것에 대해 학습하는 ML (시험점수 1~100)
	* 타임테이블에 대한 데이터 셋이 예, 아니오 로만 학습하는 ML (합격 불합격)
	* 타임테이블에 대한 데이터 셋이 A,B,C,D,E,F 등의 명확한 데이터로 학습하는 ML (A학점 F학점)

과정 
	1. 그래프를 빌드하고  (tensor 를 constant, add 등으로 조작하여 node 생성)
	2. 그래프를 실행 (sess.run(tensor))
	3. 그래프에서 결과값을 가져온다.

Tensor Rank
	1. 설명 : 0차원, 1차원, 2차원, n 차원 ...
	2. 명칭 : Scalar, Vector, Matrix, n-tensor...
	3. 표현 : s=483, v=[1,2,3,4,], m=[[1,2],[3,4,],[5,6]]...

Tensor Shapes
	* rank 내부에 엘리먼트를 얼마나 가지고 있는 지에 대한 정의
	* t=[[1,2,3],[4,5,6],[7,8,9]] 의 경우  Shapes 는 [3,3] 이 된다.
	* t=[[4,5,6],[7,8,9]] 의 경우  Shapes 는 [2,3] 이 된다.

Tensor Type
	* float32, float64, 
placeholder
	* tf.placeholder(tf.float32)   -> float32 는 변수형태
