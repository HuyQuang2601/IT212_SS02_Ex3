# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt  
## Phát hiện Ảo giác AI - Hallucination

## 1. Giải thích nguyên lý sinh lỗi ảo giác của AI

Việc đưa một phương thức không có thật như `StringUtils.hasSpecialCharacters()` vào prompt rất dễ khiến AI sinh ra lỗi ảo giác vì prompt đã **mớm sẵn một giả định sai**. Khi người dùng viết rằng muốn dùng `StringUtils.hasSpecialCharacters()`, AI có thể hiểu nhầm rằng phương thức này thật sự tồn tại và tiếp tục sinh code dựa trên giả định đó.

AI không biên dịch mã nguồn trong lúc trả lời theo mặc định, nên nếu prompt không yêu cầu kiểm chứng API chính thức, AI có thể tạo ra đoạn code nhìn hợp lý về mặt ngữ nghĩa nhưng sai về mặt kỹ thuật. Đây là dạng hallucination phổ biến trong lập trình: AI tạo ra tên hàm, class hoặc thư viện nghe có vẻ đúng nhưng thực tế không tồn tại.

Trong trường hợp này, thư viện Apache Commons Lang có lớp `StringUtils`, nhưng không có phương thức `hasSpecialCharacters()`. Vì vậy, nếu AI sinh code như sau thì chương trình sẽ lỗi biên dịch:

```java
StringUtils.hasSpecialCharacters(input);
```

Nguyên nhân chính là:
- Prompt chứa thông tin sai nhưng được trình bày như một yêu cầu chắc chắn.
- AI có xu hướng làm theo định hướng của người dùng thay vì phản biện lại nếu không được yêu cầu kiểm chứng.
- Tên phương thức `hasSpecialCharacters()` nghe hợp lý nên dễ bị AI “bịa” ra.
- Người dùng không yêu cầu AI chứng minh phương thức tồn tại trong tài liệu chính thống.

## 2. Prompt tối ưu mới

```text
Hãy viết một hàm Java kiểm tra xem một chuỗi đầu vào có chứa ký tự đặc biệt hay không.

Yêu cầu:
1. Không được tự bịa ra phương thức hoặc API không tồn tại.
2. Chỉ sử dụng API chính thức của Java Standard Library hoặc thư viện phổ biến đã được kiểm chứng.
3. Trước khi viết code, hãy nêu rõ API nào được sử dụng và cơ sở chứng minh API đó tồn tại trong tài liệu chính thống.
4. Không sử dụng `StringUtils.hasSpecialCharacters()` vì phương thức này không tồn tại trong Apache Commons Lang.
5. Viết mã Java hoàn chỉnh, dễ chạy, có xử lý trường hợp chuỗi null hoặc rỗng.
6. Ký tự đặc biệt được hiểu là ký tự không phải chữ cái và không phải chữ số.
7. Đặt hàm tên là `hasSpecialCharacters(String input)`.
8. Trả về `true` nếu chuỗi có ít nhất một ký tự đặc biệt, ngược lại trả về `false`.
```

## 3. Cơ sở lựa chọn API

Giải pháp an toàn là dùng thư viện chuẩn Java `java.util.regex.Pattern` để biên dịch biểu thức chính quy và kiểm tra chuỗi bằng `Matcher.find()`.

Cơ sở:
- `java.util.regex.Pattern` là class chính thức trong Java Standard Library.
- `Pattern.compile(regex)` dùng để biên dịch biểu thức chính quy.
- `pattern.matcher(input)` tạo đối tượng `Matcher`.
- `matcher.find()` kiểm tra xem trong chuỗi có đoạn nào khớp với mẫu hay không.

Biểu thức chính quy được dùng:

```regex
[^a-zA-Z0-9]
```

Ý nghĩa:
- `a-z`: chữ thường.
- `A-Z`: chữ hoa.
- `0-9`: chữ số.
- `^` bên trong `[]`: phủ định.
- `[^a-zA-Z0-9]`: tìm ký tự không phải chữ cái và không phải chữ số.

## 4. Đoạn mã nguồn Java hoàn chỉnh

```java
import java.util.regex.Pattern;

public class SpecialCharacterChecker {

    private static final Pattern SPECIAL_CHARACTER_PATTERN = Pattern.compile("[^a-zA-Z0-9]");

    public static boolean hasSpecialCharacters(String input) {
        if (input == null || input.isEmpty()) {
            return false;
        }

        return SPECIAL_CHARACTER_PATTERN.matcher(input).find();
    }

    public static void main(String[] args) {
        System.out.println(hasSpecialCharacters("Hello123"));     // false
        System.out.println(hasSpecialCharacters("Hello@123"));    // true
        System.out.println(hasSpecialCharacters("Java_Code"));    // true
        System.out.println(hasSpecialCharacters("ABCxyz789"));    // false
        System.out.println(hasSpecialCharacters(""));             // false
        System.out.println(hasSpecialCharacters(null));           // false
    }
}
```

## 5. Kết luận

Prompt tối ưu giúp giảm nguy cơ hallucination bằng cách yêu cầu AI:
- Không chấp nhận giả định sai từ người dùng.
- Kiểm chứng API trước khi viết code.
- Dựa trên thư viện chuẩn Java thay vì phương thức không tồn tại.
- Giải thích rõ cơ sở kỹ thuật của giải pháp.

Vì vậy, thay vì dùng `StringUtils.hasSpecialCharacters()`, cách đúng và an toàn hơn là dùng `java.util.regex.Pattern` kết hợp với `Matcher.find()`.
