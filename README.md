<!doctype html>
<html lang="ka">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Spirich — რეგისტრაცია და სია</title>
  <style>
    body { margin:0; font-family:"Fira Sans", sans-serif; background:#f2f2f7; color:#222; }
    header { background:#6c63ff; color:white; padding:20px; text-align:center; }
    nav { text-align:center; padding:15px; background:white; box-shadow:0 2px 4px rgba(0,0,0,0.05); }
    nav a { margin:0 15px; font-size:1.1rem; color:#6c63ff; text-decoration:none; font-weight:bold; }
    main { max-width:800px; margin:40px auto; background:white; padding:30px; border-radius:16px; box-shadow:0 4px 12px rgba(0,0,0,0.08); }
    h2 { color:#6c63ff; margin-top:0; }
    label { display:block; margin-bottom:15px; font-size:1.05rem; }
    input, textarea { width:100%; padding:12px; border-radius:10px; border:1px solid #ccc; margin-top:5px; font-size:1rem; }
    button { background:#6c63ff; color:white; padding:12px 22px; border:none; border-radius:10px; cursor:pointer; font-size:1.1rem; }
    button:hover { background:#5a54e3; }
    .list-item { background:#f7f7ff; padding:15px; margin-bottom:10px; border-radius:10px; }
    .small-btn { background:#ff4d4d; margin-left:10px; padding:6px 10px; font-size:0.9rem; }
    .adbox { margin-top:40px; padding:20px; background:#ffe8f2; border:2px dashed #ff5cab; border-radius:14px; }
    .adbox h3 { margin-top:0; color:#ff2f92; }
  </style>
</head>
<body>

<header>
  <h1>Spirich — რეგისტრაცია</h1>
</header>

<nav>
  <a href="#signup">რეგისტრაცია</a>
  <a href="#list">დარეგისტრირებულები</a>
</nav>

<main id="contentArea">  <div class="adbox">
      <h3>🔞 რეკლამა — DurexSis ოფიციალური პარტნიორობა</h3>
      <p>სანდო, ხარისხიანი და უსაფრთხო პროდუქტები ზრდასრულებისთვის. დისკრეტული შეფუთვა და სწრაფი მიტანა.</p>
      <ul>
        <li>• DurexSis პრემიუმ კოლექცია</li>
        <li>• უსაფრთხო მასალით დამზადებული მოწყობილობები</li>
        <li>• საუკეთესო ფასები და შეთავაზებები</li>
      </ul>
    </div>
  </main>

<script>
// ქმნის Signup გვერდს
function renderSignup(){
  document.getElementById('contentArea').innerHTML = `
    <h2>ჩაწერის ფორმა</h2>
    <p>შეავსე შენი მონაცემები და ავტომატურად გამოჩნდები სიაში.</p>

    <form id="signUpForm">
      <label>სახელი და გვარი<input type="text" name="fullname" required></label>
      <label>კონტაქტი (ტელეფონი ან ელ.ფოსტა)<input type="text" name="contact" required></label>
      <label>შენიშვნა (სურვილისამებრ)<textarea name="note" rows="3"></textarea></label>
      <button type="submit">დამატება</button>
    </form>

    <p id="responseMsg" style="display:none;color:#28a745;font-weight:bold;margin-top:20px;"></p>

    <div class="adbox">
      <h3>💖 რეკლამა — პრემიუმ ხარისხის პროდუქტები ზრდასრულებისთვის</h3>
      <p>მაღალი ხარისხის, უსაფრთხო მასალით დამზადებული მოზრდილთა პროდუქცია. დისკრეტული მიწოდება.</p>
      <ul>
        <li>• სილიკონის მასაჟორი</li>
        <li>• კომპაქტური მოწყობილობები</li>
        <li>• პრემიუმ კატეგორიის აქსესუარები</li>
      </ul>
      <p><strong>შენიშვნა:</strong> პროდუქცია არ შეიცავს მკვეთრად აშკარა ან შეუფერებელ შინაარსს.</p>
    </div>
  `;

  const form = document.getElementById('signUpForm');
  const msg = document.getElementById('responseMsg');

  form.addEventListener('submit', function(e){
    e.preventDefault();

    const user = {
      fullname: form.fullname.value,
      contact: form.contact.value,
      note: form.note.value
    };

    const users = JSON.parse(localStorage.getItem('spirichUsers') || '[]');
    users.push(user);
    localStorage.setItem('spirichUsers', JSON.stringify(users));

    msg.textContent = "წარმატებით დაემატა!";
    msg.style.display = 'block';
    form.reset();
  });
}

// ქმნის დარეგისტრირებულთა სიას
function renderList(){
  const users = JSON.parse(localStorage.getItem('spirichUsers') || '[]');

  let html = `<h2>დარეგისტრირებულები</h2>
    <div class=\"adbox\">
      <h3>🔞 რეკლამა — DurexSis ოფიციალური პარტნიორობა</h3>
      <p>სანდო, ხარისხიანი და უსაფრთხო პროდუქტები ზრდასრულებისთვის. დისკრეტული შეფუთვა და სწრაფი მიტანა.</p>
      <ul>
        <li>• DurexSis პრემიუმ კოლექცია</li>
        <li>• უსაფრთხო მასალით დამზადებული მოწყობილობები</li>
        <li>• საუკეთესო ფასები და შეთავაზებები</li>
      </ul>
    </div>`

  if(users.length === 0){
    html += `<p>ჯერ არავინ არ არის დამატებული.</p>`;
  } else {
    html += users.map((u,i)=>`
      <div class="list-item">
        <strong>${u.fullname}</strong><br>
        კონტაქტი: ${u.contact}<br>
        ${u.note ? "შენიშვნა: " + u.note : ""}
        <button class="small-btn" onclick="deleteUser(${i})">წაშლა</button>
      </div>
    `).join('');
  }

  html += `<button class="small-btn" style="background:#333;" onclick="clearAll()">ყველას წაშლა</button>`;

  document.getElementById('contentArea').innerHTML = html;
}

function deleteUser(index){
  const users = JSON.parse(localStorage.getItem('spirichUsers'));
  users.splice(index,1);
  localStorage.setItem('spirichUsers', JSON.stringify(users));
  renderList();
}

function clearAll(){
  if(confirm("ნამდვილად გსურს ყველას წაშლა?")){
    localStorage.removeItem('spirichUsers');
    renderList();
  }
}

// მარტივი routing
function router(){
  if(location.hash === '#list') renderList();
  else renderSignup();
}
window.addEventListener('hashchange', router);
router();
</script>
</body>
</html>
