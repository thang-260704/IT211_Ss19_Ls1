# IT211_Ss19_Ls1 – Vận dụng cơ bản: Token hết hạn sớm – Vấn đề Access Token

## Phần 1. Phân tích logic

### 1. Mô tả vấn đề

Hệ thống thương mại điện tử sử dụng JWT (JSON Web Token) để xác thực người dùng khi truy cập các API được bảo vệ như thông tin cá nhân, giỏ hàng và đơn hàng.

Sau khi triển khai, người dùng liên tục bị yêu cầu đăng nhập lại chỉ sau một thời gian rất ngắn, gây ảnh hưởng nghiêm trọng đến trải nghiệm sử dụng.

Đoạn mã được cung cấp:

```java
private final long ACCESS_TOKEN_EXPIRATION_MS =
        TimeUnit.SECONDS.toMillis(30);
```

### 2. Nguyên nhân gốc rễ

Biến `ACCESS_TOKEN_EXPIRATION_MS` được sử dụng để xác định thời gian sống của Access Token.

Tuy nhiên, giá trị hiện tại được thiết lập là:

```java
TimeUnit.SECONDS.toMillis(30);
```

Điều này có nghĩa Access Token chỉ tồn tại trong vòng 30 giây kể từ thời điểm được tạo.

Trong khi đó, yêu cầu nghiệp vụ quy định rằng Access Token phải có thời hạn sử dụng là 15 phút nhằm cân bằng giữa bảo mật và trải nghiệm người dùng.

Khi người dùng đăng nhập thành công, hệ thống tạo một JWT mới. Sau 30 giây, JWT này sẽ hết hạn. Mọi yêu cầu tiếp theo gửi đến các API bảo vệ sẽ không còn được xác thực thành công vì phương thức:

```java
validateToken()
```

sẽ phát hiện token đã hết hạn và trả về `false`.

Kết quả là người dùng buộc phải đăng nhập lại liên tục mặc dù vẫn đang sử dụng ứng dụng bình thường.

### 3. Kết luận

Nguyên nhân của vấn đề không nằm ở thuật toán JWT hay cơ chế xác thực mà nằm ở việc cấu hình sai thời gian sống của Access Token.

Hệ thống đang đặt thời gian hết hạn là 30 giây thay vì 15 phút theo yêu cầu nghiệp vụ.

---

## Phần 2. Thực thi

### 1. Sửa thời gian hết hạn của Access Token

Thay đổi:

```java
private final long ACCESS_TOKEN_EXPIRATION_MS =
        TimeUnit.SECONDS.toMillis(30);
```

thành:

```java
private final long ACCESS_TOKEN_EXPIRATION_MS =
        TimeUnit.MINUTES.toMillis(15);
```

Cách viết này sử dụng lớp `TimeUnit` giúp mã nguồn rõ ràng, dễ đọc và tránh nhầm lẫn giữa các đơn vị thời gian.

---

### 2. Mã nguồn hoàn chỉnh sau khi chỉnh sửa

```java
import io.jsonwebtoken.Claims;
import io.jsonwebtoken.Jwts;
import io.jsonwebtoken.SignatureAlgorithm;

import java.util.Date;
import java.util.concurrent.TimeUnit;

public class TokenService {

    private final String SECRET_KEY = "superSecretKey";

    // Access Token có thời hạn 15 phút
    private final long ACCESS_TOKEN_EXPIRATION_MS =
            TimeUnit.MINUTES.toMillis(15);

    public String generateAccessToken(String username) {

        Date now = new Date();

        Date expiryDate =
                new Date(now.getTime() + ACCESS_TOKEN_EXPIRATION_MS);

        return Jwts.builder()
                .setSubject(username)
                .setIssuedAt(now)
                .setExpiration(expiryDate)
                .signWith(SignatureAlgorithm.HS256, SECRET_KEY)
                .compact();
    }

    public boolean validateToken(String token) {

        try {

            Jwts.parser()
                    .setSigningKey(SECRET_KEY)
                    .parseClaimsJws(token);

            return true;

        } catch (Exception e) {

            return false;
        }
    }

    public Claims getClaims(String token) {

        return Jwts.parser()
                .setSigningKey(SECRET_KEY)
                .parseClaimsJws(token)
                .getBody();
    }
}
```

---

### 3. Chương trình kiểm tra thời gian sống của Token

```java
import io.jsonwebtoken.Claims;

import java.util.Date;
import java.util.concurrent.TimeUnit;

public class Main {

    public static void main(String[] args) {

        TokenService tokenService = new TokenService();

        String token =
                tokenService.generateAccessToken("user@gmail.com");

        Claims claims = tokenService.getClaims(token);

        Date issuedAt = claims.getIssuedAt();

        Date expiration = claims.getExpiration();

        long duration =
                expiration.getTime() - issuedAt.getTime();

        long minutes =
                TimeUnit.MILLISECONDS.toMinutes(duration);

        System.out.println("Issued At : " + issuedAt);

        System.out.println("Expiration: " + expiration);

        System.out.println(
                "Token Duration: " + minutes + " minutes"
        );

        System.out.println(
                "Token Valid: " +
                        tokenService.validateToken(token)
        );
    }
}
```

---

### 4. Kết quả mong đợi

Khi chạy chương trình, hệ thống sẽ hiển thị:

```text
Issued At : Tue Jun 03 10:00:00 ICT 2026
Expiration: Tue Jun 03 10:15:00 ICT 2026
Token Duration: 15 minutes
Token Valid: true
```

Kết quả cho thấy khoảng thời gian giữa thời điểm tạo token và thời điểm hết hạn là đúng 15 phút theo yêu cầu nghiệp vụ.

---

## Kết luận

Qua quá trình phân tích và sửa lỗi, nguyên nhân khiến người dùng liên tục phải đăng nhập lại là do Access Token được cấu hình chỉ có thời hạn 30 giây thay vì 15 phút.

Sau khi thay đổi giá trị:

```java
TimeUnit.SECONDS.toMillis(30)
```

thành:

```java
TimeUnit.MINUTES.toMillis(15)
```

hệ thống đã đáp ứng đúng yêu cầu nghiệp vụ. Access Token có thời hạn sử dụng 15 phút, đảm bảo tính bảo mật đồng thời mang lại trải nghiệm sử dụng liền mạch cho người dùng.
