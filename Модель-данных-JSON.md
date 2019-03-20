## Общий вид данных

{

	"course": {
		"countsOf": {
			"users": {
				"all": "Int",
				"graduated": "Int",
				"graduatedWithHonours": "Int"
			},

			"modules": "Int",
			"steps": "Int",
			"comments": "Int"
		},

		"listOf": {
			"modules": {
				"module": {
					"attempts": "Int",
					"passing": "Int",
					"comments": "Int",
					"steps": {
						"step": {
							"attempts": "Int",
							"passing": "Int",
							"comments": "Int"
						}
					}
				},

				"users": {
					"user": {
						"progressBy": {
							"course": {
								"attempts": "Int",
								"comments": "Int",
								"percent": "Float",
								"successPassing": "Bool"
							},

							"modules": {
								"module": {
									"attempts": "Int",
									"comments": "Int",
									"successPassing": "Bool"
								}
							},

							"steps": {
								"step": {
									"attempts": "Int",
									"comments": "Int",
									"successPassing": "Bool"
								}
							}
						}
					}
				}
			}
		}
	}
}