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