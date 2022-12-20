Geliştirğimiz bu özelliği kullanmak için WooCommerce panelinden oluşturduğunuz rest api kodunuzun yazma yetkisi bulunması gerekmektedir.

WooCommerce tarafında oluşturduğunuz **consumer_key** ve **consumer_secret** ile [Basic access authentication](https://en.wikipedia.org/wiki/Basic_access_authentication) methodu ile login olarak post isleminizi yapabilirsiniz. 

Post yapılacak API WC endpoint adresi

**/wp-json/wc/v3/kargo_takip**


Post işlemi sırasında gerekli olan parametreler form-data şeklinde gönderilmelidir.

| Parametre Adı   |      İçeriği      |  Zorunlu mu ? |
|----------|:-------------:|------:|
| order_id |  Şipariş numarası buraya girilmelidir WooCommerce da bulunan | EVET |
| shipment_company |  Kargo şirketinin adı burada ki kargo listesinden kısa isimlerini bulabilirsiniz [Kargo Listesi](https://github.com/unbelievable-digital/kargo-takip-turkiye/wiki/API-Kargo-Sirketi-Listesi) | EVET |
| tracking_code |  Kargo Takip Kodu | EVET |


Örnek cURL işlemi

`curl --location --request POST 'https://domain.com/wp-json/wc/v3/kargo_takip' \`
`--header 'Authorization: Basic Y2tfNjY0ZmI0MDUzYTJiNmRlZmY0ZjRmNmZmYzZkNzZmZDBmMDJjMjI4YTpjc185N2JmMmM3YTQ0NGJmYzEzYTU2ZmIzN2E5YjgzNzllZmJiZTVjMDAw' \`
`--form 'order_id="73"' \`
`--form 'shipment_company="aras"' \`
`--form 'tracking_code="123"'`


Referans https://woocommerce.github.io/woocommerce-rest-api-docs/#authentication-over-https 