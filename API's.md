**Endpoint for Page Contents** <br>

`$baseUrl . '/api/v2/content-pages'` where $baseUrl is the marketplace url (e.g codemafia.arcadier.io)<br>
<b>Authorization</b> : admin token only.

**Sample code**: <br>
`$baseUrl = getMarketplaceBaseUrl();` <br>
`$admin_token = getAdminToken();`<br>
`$customFieldPrefix = getCustomFieldPrefix();`<br>

`$data = [`<br>
    `'Title' => $title,`<br>
    `'Content' => $contents,`<br>
    `'ExternalURL'=> $urls,`<br>
    `'CreatedDateTime' => $timestamp2,`<br>
    `'ModifiedDateTime' => $timestamp2,`<br>
    `'Active' => true,`<br>
    `'Available' => $isAvailbleTo,`<br>
    `'VisibleTo' => $isVisibleTo,`<br>
    `'Meta' => $meta2,     `<br>
`];`<br>
`$url = $baseUrl . '/api/v2/content-pages';`<br>
`$result = callAPI("POST", $admin_token['access_token'], $url, $data);`<br>

**Endpoint to Rewrite the requested URL**
[Why do we need to rewrite URLs?](https://www.smashingmagazine.com/2011/11/introduction-to-url-rewriting/)<br>
`$url = $baseUrl . '/api/v2/rewrite-rules';`<br>
<b>Authorization</b> : admin token only. <br>
**Sample Code**<br>
`protocol = strpos(strtolower($_SERVER['SERVER_PROTOCOL']),'https') === FALSE ? 'http' : 'https';` <br>
`$urlexp =   explode("/", parse_url($_SERVER['REQUEST_URI'], PHP_URL_PATH)); `<br>
`$host  = $urlexp[0];`<br>
`$host1 = $urlexp[1];`<br>
`$host2 = $urlexp[2];`<br>
`$host3 = $urlexp[3];`<br>
`$host4 = $urlexp[4];`<br>
`$host5 = $urlexp[5];`<br>
`$pathURL =  '/' .  'user' .'/' . $host2 . '/' . $host3 . '/'. 'getpages.php' . '?pageid=' . $pageId;`<br>
`// POST THE DATA`<br>
`$data = [`<br>
    `'Key' => $shortURL,`<br>
    `'Value' => $pathURL,`<br>
`];`

`$url = $baseUrl . '/api/v2/rewrite-rules';`
`$result = callAPI("POST", $admin_token['access_token'], $url, $data);`

