```css
    .people-cards-list {
      list-style: none;
    }
    .profile-container {
      display: flex;
      flex-direction: column;
      align-items: center;
      border: 1px solid #ccc;
      /* width: 300px; */
    }

    .thumbnail {
      height: 200px;
      width: 200px;
      border-radius: 50%;
      display: block;  
    }

     .info * {
      text-align: center;
    }
```
```html
<ul class="people-cards-list">
    <li id="card-1234" class="card pymk-card" data-unique-id="0">
        <!-- ... contents -->
       <div class="profile-container">
         <img class="thumbnail" src="https://organicthemes.com/demo/profile/files/2012/12/profile_img.png"></img>
         <div class="info">
           <div class="position">photograher</div>
           <div class="address">San Jose</div>
           <div class="connection">a and 13 others</div>
         </div>
       </div>
       <button class="bt-request-buffed buffed-blue-bkg-1" title="Connect with ..."></button>
    </li>
    <li id="card-5678" class="card pymk-card" data-unique-id="1">
    <li id="card-9012" class="card pymk-card" data-unique-id="2">
    <!-- and so on -->
</ul>
```