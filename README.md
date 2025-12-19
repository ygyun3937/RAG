# RAG
Rag Test Program

### 1. 일반적인 RAG
     1) 데이터 처리
       - 문서나 텍스트를 Chunk 단위로 쪼개기
       - Embedding을 해서 벡터로 변환
       - 벡터를 DB에 저장
     2) 질문 & 응답
       - 질문의 내용을 Embedding을 해서 벡터로 변환 
       - 데이터 DB와 처리된 벡터의 유사도를 비교
       - 유사 데이터를 AI Agent를 활용하여 답변

       
### 2. SQL 방식 RAG
     1) 데이터 처리
       - 정형 데이터를 행별로 구분하여 DB에 적재 (CSV, XLSX)    
          : 데이터를 벡터화 하지않고 적재
     2) 질문 & 응답
       - 질문에 대한 SQL을 AI 자동으로 생성
       - DB에서 SQL로 데이터를 추출하여 답변
       
