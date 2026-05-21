# ai-code-reviewer
Automated PR code reviewer powered by Gemini AI

## 테스트 코드
아래는 AI 코드 리뷰 테스트를 위한 임시 함수입니다.

```kotlin
fun calculateAverage(scores: List<Int>?): Int {
    var sum = 0
    for (score in scores!!) {
        sum += score
    }
    return sum / scores.size
}
