<html>
<body>
<!--StartFragment-->
Code | Description | When it occurs
-- | -- | --
200 | OK | Successful login or protected route access
201 | Created | User registered successfully
400 | Bad Request | Invalid input or credentials
401 | Unauthorized | Missing or invalid token
500 | Internal Server Error | Server-side error

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>


🔍 Testing the API
Using Postman
Import collection: [[Postman Collection]]
Set environment variables
Test each endpoint
Using JavaScript
```
// Complete flow example
const testAPI = async () => {
  // 1. Register
  const registerResponse = await fetch('/api/auth/register', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username: 'testuser', password: 'test123' })
  });
  
  // 2. Login
  const loginResponse = await fetch('/api/auth/login', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ username: 'testuser', password: 'test123' })
  });
  const { token } = await loginResponse.json();
  
  // 3. Access protected route
  const protectedResponse = await fetch('/api/auth/protected', {
    headers: { 'Authorization': `Bearer ${token}` }
  });
};
```
