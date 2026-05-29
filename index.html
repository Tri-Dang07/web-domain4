# web-domain4
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Công cụ Phân tích URL Giả lập</title>
  <style>
    /* CSS nội bộ căn chỉnh form chuyên nghiệp */
    body {
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      background-color: #f0f2f5;
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      margin: 0;
    }
    .form-container {
      background: #ffffff;
      padding: 30px;
      border-radius: 10px;
      box-shadow: 0 4px 15px rgba(0,0,0,0.08);
      width: 100%;
      max-width: 550px;
    }
    h2 {
      margin-top: 0;
      color: #1a73e8;
      font-size: 24px;
      text-align: center;
    }
    p {
      color: #666;
      font-size: 14px;
      text-align: center;
      margin-bottom: 25px;
    }
    .form-group {
      display: flex;
      gap: 10px;
    }
    input[type="url"] {
      flex: 1;
      padding: 12px 15px;
      border: 2px solid #ddd;
      border-radius: 6px;
      font-size: 15px;
      outline: none;
      transition: border-color 0.3s;
    }
    input[type="url"]:focus {
      border-color: #1a73e8;
    }
    button {
      background-color: #1a73e8;
      color: white;
      border: none;
      padding: 0 20px;
      border-radius: 6px;
      font-size: 15px;
      font-weight: bold;
      cursor: pointer;
      transition: background 0.2s;
      white-space: nowrap;
    }
    button:hover {
      background-color: #1557b0;
    }
    #result-box {
      margin-top: 20px;
      padding: 15px;
      background-color: #f8f9fa;
      border-left: 4px solid #1a73e8;
      border-radius: 4px;
      display: none; /* Ẩn mặc định, chỉ hiện khi nhấn nút */
    }
  </style>
</head>
<body>

  <div class="form-container">
    <header>
      <h2>Bộ Phân Tách Thành Phần URL</h2>
      <p>Nhập một đường dẫn URL bất kỳ để bóc tách Giao thức, Tên miền, Đường dẫn...</p>
    </header>

    <main>
      <form onsubmit="moPhỏngPhanTich(event)">
        <div class="form-group">
          <input 
            type="url" 
            id="url-input" 
            placeholder="Ví dụ: https://example.com/products/list?page=2#top" 
            required
          >
          <button type="submit">Phân tích URL</button>
        </div>
      </form>

      <div id="result-box">
        <strong style="color: #2c3e50;">Kết quả phân tích (Giả lập):</strong>
        <p id="analysis-text" style="text-align: left; margin: 10px 0 0 0; font-family: monospace; color: #333;"></p>
      </div>
    </main>
  </div>

  <script>
    function moPhỏngPhanTich(event) {
      event.preventDefault(); // Ngăn việc tải lại trang khi bấm nút
      
      const urlValue = document.getElementById('url-input').value;
      const resultBox = document.getElementById('result-box');
      const analysisText = document.getElementById('analysis-text');
      
      try {
        // Sử dụng đối tượng URL có sẵn của JavaScript để bóc tách thật
        const parsedUrl = new URL(urlValue);
        
        analysisText.innerHTML = `
          • <b>Protocol (Giao thức):</b> ${parsedUrl.protocol}<br>
          • <b>Domain (Tên miền):</b> ${parsedUrl.hostname}<br>
          • <b>Path (Đường dẫn):</b> ${parsedUrl.pathname}<br>
          • <b>Query (Tham số):</b> ${parsedUrl.search || 'Không có'}<br>
          • <b>Fragment (Phân đoạn):</b> ${parsedUrl.hash || 'Không có'}
        `;
      } catch (error) {
        // Phòng trường hợp nhập chuỗi không đúng định dạng URL chuẩn
        analysisText.innerHTML = `<span style="color: red;">URL không hợp lệ. Vui lòng nhập đầy đủ cả giao thức (vd: https://...)</span>`;
      }
      
      // Hiển thị khung kết quả
      resultBox.style.display = 'block';
    }
  </script>

</body>
</html>
