<html>
<body>
<!--StartFragment--><p data-start="195" data-end="252">You can copy-paste this directly into a GitHub Wiki page.</p>
<hr data-start="254" data-end="257">
<h1 data-start="259" data-end="283">PassGuard – Test Cases</h1>
<p data-start="285" data-end="402">This page documents the functional, security, and UI test cases for the <strong data-start="357" data-end="401">PassGuard Secure Secret Sharing Platform</strong>.</p>
<hr data-start="404" data-end="407">
<h2 data-start="409" data-end="429">Table of Contents</h2>
<ol data-start="430" data-end="907">
<li data-start="430" data-end="484">
<p data-start="433" data-end="484"><a data-start="433" data-end="482" class="decorated-link cursor-pointer" rel="noopener">Authentication Module<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="485" data-end="545">
<p data-start="488" data-end="545"><a data-start="488" data-end="543" class="decorated-link cursor-pointer" rel="noopener">Secret Management Module<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="546" data-end="586">
<p data-start="549" data-end="586"><a data-start="549" data-end="584" class="decorated-link cursor-pointer" rel="noopener">Sharing Module<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="587" data-end="637">
<p data-start="590" data-end="637"><a data-start="590" data-end="635" class="decorated-link cursor-pointer" rel="noopener">Email Notifications<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="638" data-end="680">
<p data-start="641" data-end="680"><a data-start="641" data-end="678" class="decorated-link cursor-pointer" rel="noopener">Settings Module<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="681" data-end="727">
<p data-start="684" data-end="727"><a data-start="684" data-end="725" class="decorated-link cursor-pointer" rel="noopener">Security Features<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="728" data-end="773">
<p data-start="731" data-end="773"><a data-start="731" data-end="771" class="decorated-link cursor-pointer" rel="noopener">UI / UX Validation<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="774" data-end="808">
<p data-start="777" data-end="808"><a data-start="777" data-end="806" class="decorated-link cursor-pointer" rel="noopener">API Testing<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="809" data-end="863">
<p data-start="812" data-end="863"><a data-start="812" data-end="861" class="decorated-link cursor-pointer" rel="noopener">Test Environment Setup<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
<li data-start="864" data-end="907">
<p data-start="868" data-end="907"><a data-start="868" data-end="907" class="decorated-link cursor-pointer" rel="noopener">Notes for Testers<span aria-hidden="true" class="ms-0.5 inline-block align-middle leading-none"><svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" aria-hidden="true" data-rtl-flip="" class="block h-[0.75em] w-[0.75em] stroke-current stroke-[0.75]"><use href="/cdn/assets/sprites-core-i9agxugi.svg#304883" fill="currentColor"></use></svg></span></a></p>
</li>
</ol>
<hr data-start="909" data-end="912">
<h2 data-start="914" data-end="941">1. Authentication Module</h2>
<h3 data-start="943" data-end="968">1.1 User Registration</h3>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex w-fit flex-col-reverse">
ID | Test Case | Steps | Expected Result
-- | -- | -- | --
AUTH-001 | Register with valid email and password | Navigate to /register, enter valid email & strong password, submit | Account created, verification email sent
AUTH-002 | Register with existing email | Register using already-registered email | Error: Email already registered
AUTH-003 | Register with weak password | Enter password < 8 characters | Validation error displayed
AUTH-004 | Register with mismatched passwords | Password and confirm password differ | Error: Passwords don't match
AUTH-005 | Register with invalid email format | Email missing @ or domain | Email format validation error

</div></div><!--EndFragment-->
</body>
</html>