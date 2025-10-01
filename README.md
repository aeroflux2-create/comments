<!DOCTYPE html>
<html lang="ro">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Comments Section</title>
<style>
  body {
    font-family: Arial, sans-serif;
  }

  #comments-container {
    max-width: 800px;
    margin: 30px auto;
    padding: 20px;
    border: 1px solid #ddd;
    border-radius: 10px;
    background-color: #f9f9f9;
  }

  #comments-container h2 {
    margin-bottom: 15px;
    color: #007bff;
    text-align: center;
  }

  .utterances-frame {
    width: 100% !important;
    border: none !important;
    min-height: 300px;
  }
</style>
</head>
<body>

<div id="comments-container">
  <h2>💬 Comments</h2>
  <!-- Utterances will be embedded here -->
  <div id="utterances-comments"></div>
</div>

<script src="https://utteranc.es/client.js"
        repo="aeroflux2/aeroflux2"
        issue-term="pathname"
        label="💬 comments"
        theme="github-light"
        crossorigin="anonymous"
        async>
</script>

</body>
</html>
