se debe usar una etiqueta que se llama '<xmod:IfEmpty Value='[[Seller_Image]]'>', de la siguiente manera:

<DetailTemplate>
    
  <div class="media">
    <a class="media-left" href="#">
      <xmod:IfNotEmpty Value='[[Seller_Image]]'>
        <img class="img-thumbnail" src="/Portals/[[Portal:ID]]/Classifieds/SellerImages/thm_[[Seller_Image]]" style="max-width: 100px" alt="[[Seller_Name]]">
      </xmod:IfNotEmpty>
      <xmod:IfEmpty Value='[[Seller_Image]]'>
        <img class="img-thumbnail" src="/Portals/0/avatar.png" style="max-width: 100px" alt="[[Seller_Name]]">
      </xmod:IfEmpty>
    </a>
    <div class="media-body">
      <h4 class="media-heading">[[Seller_Name]]</h4>
      <h5>SellerID: [[SellerID]]</h5>
      <h5>User: [[Username]] ([[UserID]])</h5>
      <h5>Level: [[Level_Name]] ([[Seller_Level]])</h5>
      <h5>Approved Ads: [[Approved_Ads]]</h5>
    </div>
  </div>
  
  ...
</DetailTemplate>