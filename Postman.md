# Postman info

## Link

### `/`

- Print main web page.

### `/upload/`

- Upload test data.

### `/forecast/`

- Download forecasted data.

### `/mail/`

- Send mail.

## How to test

- Run server program in local.
- Import this in postman.

```
{
	"variables": [],
	"info": {
		"name": "I2MAX-LearningProject",
		"_postman_id": "637f7e39-3829-e783-54b7-88ed8cf526eb",
		"description": "",
		"schema": "https://schema.getpostman.com/json/collection/v2.0.0/collection.json"
	},
	"item": [
		{
			"name": "웹 페이지",
			"request": {
				"url": "127.0.0.1:5000",
				"method": "GET",
				"header": [],
				"body": {},
				"description": ""
			},
			"response": []
		},
		{
			"name": "데이터 업로딩",
			"request": {
				"url": "127.0.0.1:5000/upload/",
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"description": ""
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n        \"Data\": [20.0, 30.0, 401.0, 50.0, 60.0, 70.0],\n        \"Date\": [\"2017-08-11\", \"2017-08-12\", \"2017-08-13\", \"2017-08-14\", \"2017-08-15\", \"2017-08-16\"],\n        \"Day\": 2\n}"
				},
				"description": ""
			},
			"response": []
		},
		{
			"name": "데이터 다운로딩",
			"request": {
				"url": "127.0.0.1:5000/forecast/",
				"method": "POST",
				"header": [
					{
						"key": "Content-Type",
						"value": "application/json",
						"description": ""
					}
				],
				"body": {
					"mode": "raw",
					"raw": "{\n        \"ProcessId\": 2\n}"
				},
				"description": ""
			},
			"response": []
		},
		{
			"name": "메일 전송",
			"request": {
				"url": "127.0.0.1:5000/mail/",
				"method": "POST",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "name",
							"value": "Anonymous",
							"description": "",
							"type": "text"
						},
						{
							"key": "email",
							"value": "Anonymous@example.com",
							"description": "",
							"type": "text"
						},
						{
							"key": "message",
							"value": "Example mail message",
							"description": "",
							"type": "text"
						}
					]
				},
				"description": ""
			},
			"response": []
		}
	]
}
```

- Press send button.