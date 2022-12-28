<h2>📌 Commit Message 작성 규칙</h2>
<p>유형들이 복합적으로 포함되어 있을 경우, 되도록 커밋을 분리한다.</p>
<p>분리가 어려운 경우 아래 순서상 상위 항목의 유형으로 작성한다. (eg. 기능과 테스트가 모두 포함된 경우 기능으로 작성)</p>
<ul>
<li><strong>✨ feat</strong>: 기능 추가, 삭제, 변경 - 제품 코드 수정 발생</li>
<li><strong>💄 design</strong>: CSS 등 사용자 UI 디자인 변경 - 제품 코드 수정 발생 (하지만 동작에 영향을 주는 변경은 없음)</li>
<li><strong>🐛 fix</strong>: 버그 수정 - 제품 코드 수정 발생</li>
<li><strong>📝 docs</strong>: 문서 추가, 삭제, 변경 - 코드 수정 없음</li>
<li><strong>🎨 style</strong>: 코드 형식, 정렬, 주석 등의 변경, eg. 세미콜론 추가 - 제품 코드 수정 발생, 하지만 동작에 영향을 주는 변경은 없음</li>
<li><strong>♻️ refactor</strong>: 파일구조 변경, 코드 리펙토링, eg. renaming a variable - 제품코드 수정 발생</li>
<li><strong>🧪 test</strong>: 테스트 코드 추가, 삭제, 변경 등 - 제품 코드 수정 없음. 테스트 코드에 관련된 모든 변경에 해당</li>
<li><strong>🔧 config</strong>: 의존성 모듈 등, 기타 설정 - 제품 코드 수정 없음</li>
<li><strong>🌱 chore</strong>: 설정 변경, 잡다한 업무</li>
<li><strong>etc</strong>: 위에 해당하지 않는 모든 변경, eg. 빌드 스크립트 수정, 패키지 배포 설정 변경 - 코드 수정 없음</li>
</ul>
<h2>✍️ Commit Message 예시</h2>


코드 | 텍스트 표시 내용
-- | --
컨벤션 | ✨ feat: [#issuenumber] 기능 구현 내용
예시 | ✨ feat: [#1] CommonInput 컴포넌트 구현


<h2>🗂️ commit message emoji</h2>


타입 | 이모지 | 이모지 코드 | 코드 수정 여부 | 코드 동작에 영향 | 설명
-- | -- | -- | -- | -- | --
Initial Commit | 🎉 | `:tada:` | X | X | 프로젝트 초기 설정
feat | ✨ | `:sparkles:` | O | O | 기능 추가, 삭제, 변경 - 제품 코드 수정 발생
design | 💄 | `:lipstick:` | O | O | CSS 등 사용자 UI 디자인 변경 - 제품 코드 수정 발생
fix | 🐛 | `:bug:` | O | O | 버그 수정
docs | 📝 | `:memo:` | X | X | 문서 추가, 삭제, 변경 - 코드 수정 없음
style | 🎨 | `:art:` | O | X | 코드 컨벤션 수정 - 동작에 영향을 주는 변경 없음
refactor | ♻️ | `:recycle:` | O | O | 파일구조 변경, 코드 리팩토리  - 제품코드 수정 발생
test | 🧪 | `:test_tube:` | X | X | 테스트 코드 관련 수정 - 제품 코드 수정 ❌
config | 🔧 | `:wrench:` | X | X | 의존성 모듈 등, 기타 설정
chore | 🌱 | `:seedling:` | X | X | 설정 변경, 빌드 업무 수정, 잡다한 업무
!BREAKING CHANGE | 💥 | `:boom:` | O | O | 커다란 api 변경의 경우
!HOTFIX | 🚑 | `:ambulance:` | O | O | 급하게 치명적인 버그를 고쳐야하는 경우


