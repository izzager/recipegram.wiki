```
{
	"info": {
		"_postman_id": "6102c591-fac7-4856-93f0-53030b08f023",
		"name": "recipegram",
		"schema": "https://schema.getpostman.com/json/collection/v2.1.0/collection.json"
	},
	"item": [
		{
			"name": "/api/users",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/users",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"users"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/users/{id}",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/users/1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"users",
						"1"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/users/{id}/subscribe",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/users/2/subscribe",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"users",
						"2",
						"subscribe"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/users/{id}/unsubscribe",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/users/2/unsubscribe",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"users",
						"2",
						"unsubscribe"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/recipes",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes/{id}",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/recipes/1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes",
						"1"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes/{id}/like",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/recipes/1/like",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes",
						"1",
						"like"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes/{id}/dislike",
			"request": {
				"method": "POST",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/recipes/1/dislike",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes",
						"1",
						"dislike"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "raw",
					"raw": " {\r\n        \"category\": \"Breakfast\",\r\n        \"recipeName\": \"Omelet\",\r\n        \"difficulty\": 3,\r\n        \"description\": \"tasty omelet\",\r\n        \"cookTime\": 15\r\n}\r\n",
					"options": {
						"raw": {
							"language": "json"
						}
					}
				},
				"url": {
					"raw": "localhost:8080/api/recipes",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/recipes/{id}",
			"request": {
				"method": "DELETE",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/recipes/1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"recipes",
						"1"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/steps",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps/{id}",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/steps/7",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps",
						"7"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps/byIdRecipe/{id}",
			"request": {
				"method": "GET",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/steps/byIdRecipe/1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps",
						"byIdRecipe",
						"1"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "stepDto",
							"value": "{\"recipeId\" : 1,\"description\" : \"take eggs\"}",
							"contentType": "application/json",
							"type": "text"
						},
						{
							"key": "file",
							"type": "file",
							"src": "/D:/фотки/bcRef1G-_400x400.png"
						}
					]
				},
				"url": {
					"raw": "localhost:8080/api/steps",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps",
			"request": {
				"method": "PATCH",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "stepDto",
							"value": "{ \"description\" : \"take egg\"}",
							"contentType": "application/json",
							"type": "text"
						},
						{
							"key": "file",
							"type": "file",
							"src": "/D:/фотки/Скан_20201009 (4).jpg"
						}
					]
				},
				"url": {
					"raw": "localhost:8080/api/steps/7",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps",
						"7"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/steps/{id}",
			"request": {
				"method": "DELETE",
				"header": [],
				"url": {
					"raw": "localhost:8080/api/steps/1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"steps",
						"1"
					]
				}
			},
			"response": []
		},
		{
			"name": "/api/uploadPhoto",
			"request": {
				"method": "POST",
				"header": [],
				"body": {
					"mode": "formdata",
					"formdata": [
						{
							"key": "file",
							"type": "file",
							"src": "/D:/фотки/Скан_20201009 (4).jpg"
						}
					]
				},
				"url": {
					"raw": "localhost:8080/api/uploadPhoto?idNo=1",
					"host": [
						"localhost"
					],
					"port": "8080",
					"path": [
						"api",
						"uploadPhoto"
					],
					"query": [
						{
							"key": "idNo",
							"value": "1"
						}
					]
				}
			},
			"response": []
		}
	],
	"auth": {
		"type": "basic",
		"basic": [
			{
				"key": "password",
				"value": "adminpass",
				"type": "string"
			},
			{
				"key": "username",
				"value": "admin",
				"type": "string"
			}
		]
	},
	"event": [
		{
			"listen": "prerequest",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		},
		{
			"listen": "test",
			"script": {
				"type": "text/javascript",
				"exec": [
					""
				]
			}
		}
	]
}
```