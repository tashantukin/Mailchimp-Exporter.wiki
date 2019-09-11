This facility is a big help for developers to explore Mailchimp API integrated with their own data. <br>
See what calls are available, and how we format the data that's returned. <br>

Get an **API key** from your **Mailchimp** account, then copy and paste it here to get started. <br> The API Playground isn't a sandbox, so any actions you take affect your account data. [Mailchimp API Playground](https://us1.api.mailchimp.com/playground/?_ga=2.14473719.1772164464.1568161954-1531039758.1567472957) <br>

<img src="https://i.ibb.co/b5zWDmr/Screenshot-56.png" alt="Screenshot-56" border="0"> <br>

Check live data of **Lists (Audiences)** and **Batches** from your own integration. <br>

<img src="https://i.ibb.co/J57XcXz/Screenshot-57.png" alt="Screenshot-57" border="0"> <br>

# **View all batch operations** <br>
Please take note that **there are only 10 random responses can be displayed** on the lists, but we can call all the responses by adding `count=xx ` as parameter like `https://us10.api.mailchimp.com/3.0/lists?count=50`. See [Mailchimp Pagination](https://yizeng.me/2016/04/30/work-with-mailchimp-api-3-0s-pagination/) for more details.

<img src="https://i.ibb.co/dpxCj6K/Screenshot-58.png" alt="Screenshot-58" border="0"> <br>

## Batch Response <br>
Sample batch response from one batch operation. <br>
<img src="https://i.ibb.co/TPPQpsN/Screenshot-60.png" alt="Screenshot-60" border="0"> <br>
### Details include the following: <br>
**Batch ID** - Id of the batch operation <br>
**Status**  - batch status <br>
**pending** - Processing on the batch operation has not started.<br> 
**preprocessing** - The batch request is being broken up into smaller operations to speed up processing.<br>
**started** - Processing has started. <br>
**finalizing** - Processing is complete, but the results are being compiled and saved.<br>
**finished** -  Processing is done. You can now retrieve the results from the URL in response_body_url.<br>
**Total Operations** - The total number of operations to be processed. <br>
**Finished Operations** - The number of operations that have processed. <br>
**Errored Operations** -  The number of operations that returned a non-200 response <br>

To get the detailed results of batch operation,A GET call to the URL returned in the batch resources response_body_url returns a gzipped tar archive of JSON files that contain the results of operations in the following format: <br>
**Sample unsuccessful response** <br>
`[` <br>
    `{`<br>
        `"status_code": 400,` <br>
        `"operation_id": null,` <br>
        `"response": "{\"type\":\"http:\/\/developer.mailchimp.com\/documentation\/mailchimp\/guides\/error-glossary\/\",\"title\":\"Member Exists\",\"status\":400,\"detail\":\"xxx@gmail.com is already a list member. Use PUT to insert or update list members.\",\"instance\":\"\"}"`<br>
    `},`<br>
    `
]<br>

**Sample Successful response**  <br>
 `{ ` <br>
        `"status_code": 200,` <br>
        `"operation_id": null,` <br>
       `"response":"`  <br>`{\"id\":\"7d687f11b9b3c0e1268de3d4bf99dafe\",\"email_address\":\"narugggska@gmail.com\",\"unique_email_id\":\"6b09d63c1f\" <br>,\"email_type\":\"html\",\"status\":\"subscribed\",\"merge_fields\": {\"FNAME\":\"\",\"LNAME\":\"\",\"ADDRESS\":\"\",\"PHONE\":\"\",\"BIRTHDAY\":\"\"},\"stats\": {\"avg_open_rate\":0,\"avg_click_rate\":0},\"ip_signup\":\"\",\"timestamp_signup\":\"\",\"ip_opt\":\"\",\"timestamp_opt\":<br>\"2019-02-07T07:05:25+00:00\",\"member_rating\":2,\"last_changed\":\"2019-02-07T07:05:25+00:00\",\"language\":\"\",\"vip\":false,\"email_client\":\"\",\"location\":.... ` <br>
    `},` 

Check [Mailchimp Documentation](https://developer.mailchimp.com/documentation/mailchimp/guides/how-to-use-batch-operations/) for more details.

