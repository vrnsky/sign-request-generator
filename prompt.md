Your task is build web application. This web application must do following 
 
- Accept JSON (request)
- Accept binary files (.xlsx, .sig) and sign files (.sig extension)

Example of input
```json
{
	"additionalInfo": null,
	"additionalLawyerApproval": null,
	"bankAdvice": null,
	"bankComment": "doc_executedContracts: Согласовать документ; doc_finReportQ: Согласовать документ; doc_principalFinReport: Согласовать документ; doc_principalForm: Согласовать документ",
	"calculatedCommission": null,
	"comments": null,
	"commission": null,
	"corpRequirements": null,
	"decisionOptions": [
		{
			"code": "SEND_TO_BANK",
			"isCommentRequired": false,
			"text": "Отправить в Банк"
		},
		{
			"code": "REJECT",
			"isCommentRequired": true,
			"text": "Отправить заявку в Архив"
		},
		{
			"code": "REWORK",
			"isCommentRequired": false,
			"text": "На заполнение заявки"
		}
	],
	"documents": [
		{
			"comment": "Согласовать документ",
			"files": [
				{
					"detachedSignature": null,
					"fileId": "8a8a8f2c9aa62944019b038e1b0409cf",
					"fileName": "1.pdf",
					"mimeType": null
				}
			],
			"group": null,
			"type": "doc_executedContracts"
		},
		{
			"comment": "Согласовать документ",
			"files": [
				{
					"detachedSignature": null,
					"fileId": "8a8a8f2c9aa62944019b0390668609d2",
					"fileName": "5.txt",
					"mimeType": null
				}
			],
			"group": null,
			"type": "doc_finReportQ"
		},
		{
			"comment": "Согласовать документ",
			"files": [
				{
					"detachedSignature": null,
					"fileId": "8a8a8f2c9aa62944019b0390666d09d1",
					"fileName": "5.txt",
					"mimeType": null
				}
			],
			"group": null,
			"type": "doc_principalFinReport"
		},
		{
			"comment": "Согласовать документ",
			"files": [
				{
					"detachedSignature": null,
					"fileId": "8a8a8f2c9aa62944019b0390943a09d4",
					"fileName": "bg_questionnaire_individual.docx",
					"mimeType": null
				}
			],
			"group": null,
			"type": "doc_principalForm"
		}
	],
	"limitWarning": null,
	"orderId": "f94efe66-a982-4a7b-86c6-a1947cba8906",
	"orderNumber": "001165",
	"orderStatus": "PendingAgent",
	"processDefinitionKey": "bg-pa-limit-check",
	"provisions": [],
	"rejectionDescription": null,
	"requirements": {
		"bank": null,
		"documents": [
			{
				"error": "Согласовать документ",
				"group": null,
				"title": "Исполненный(ые) контракт(ы) и подписанный(ые) акт(ы) приема-передачи товаров (выполнения работ, оказания услуг)",
				"type": "doc_executedContracts"
			},
			{
				"error": "Согласовать документ",
				"group": null,
				"title": "Бухгалтерская отчетность - бухгалтерский баланс и отчет о прибылях и убытках последний квартал.",
				"type": "doc_finReportQ"
			},
			{
				"error": "Согласовать документ",
				"group": null,
				"title": "Бухгалтерская отчётность.",
				"type": "doc_principalFinReport"
			},
			{
				"error": "Согласовать документ",
				"group": null,
				"title": "Анкета клиента",
				"type": "doc_principalForm"
			}
		],
		"exception": null,
		"profile": []
	},
	"retailRequirements": null,
	"statusDescription": "Заявка ожидает обновления данных",
	"taskDefinitionKey": "UserTaskInitiatorSignDocs",
	"taskDescription": null,
	"taskName": "Подписать документы",
	"uncompletedLimitOrderId": null,
	"url": null
}
```

The app must convert binary and sign files to base64, and provide modified request with only documents node. 
Example
```json
{
  "documents": [
    {
      "type": "doc_principalForm",
      "files:": [
        {
          "detachedSignature": {
            "type": "CMS",
            "signature": "Bas64 content of .sig file"
          },
          "value": "Base 64 content of binary file (not a .sig file!)"
        }
      ]
    }
  ]
}
```

In the img folder you may find low-fidelity mockup.
On the button check app must do following thing:
- Form request with following structure
```json
{
  "Source": "Converted to bytes base64 from document[x].value (modified request)",
  "Content": "Converted to bytes base64 from document[x].detachedSignature (modified request)",
  "SignatureType": "CMS"
}
```

Send this request to https://dss.cryptopro.ru/verify/rest/api/signatures
Make interface plausible and follow modern standards, keep logic and structure of code simple.
Use appropriate technologies for this task, do not use Java or Spring Boot. Choose something that is easy to deploy on Netlify