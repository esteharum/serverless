mkdir python

pip install psycopg2-binary boto3 requests pandas openpyxl aws-xray-sdk \
  -t python/ \
  --platform manylinux2014_x86_64 \
  --implementation cp \
  --python-version 3.11 \
  --only-binary=:all:

zip -r dependencies.zip python/

aws s3 cp dependencies.zip s3://lks-layer-upload/dependencies.zip
Setelah itu publish versi layer baru dari S3:
bash

//state
{
  "Comment": "Techno Order Processing Workflow",
  "StartAt": "ValidateOrder",
  "States": {
    "ValidateOrder": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-order-management:live",
        "Payload": {
          "action": "validate",
          "orderId.$": "$.orderId",
          "customerId.$": "$.customerId",
          "items.$": "$.items",
          "totalAmount.$": "$.totalAmount"
        }
      },
      "ResultPath": "$.validationResult",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException", "Lambda.AWSLambdaException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "OrderFailed",
          "ResultPath": "$.errorInfo"
        }
      ],
      "Next": "ProcessPayment"
    },
    "ProcessPayment": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-process-payment:live",
        "Payload": {
          "orderId.$": "$.orderId",
          "totalAmount.$": "$.totalAmount"
        }
      },
      "ResultPath": "$.paymentResult",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "OrderFailed",
          "ResultPath": "$.errorInfo"
        }
      ],
      "Next": "PaymentChoice"
    },
    "PaymentChoice": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.paymentResult.Payload.paymentStatus",
          "StringEquals": "success",
          "Next": "UpdateInventory"
        }
      ],
      "Default": "PaymentFailed"
    },
    "UpdateInventory": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-update-inventory:live",
        "Payload": {
          "orderId.$": "$.orderId",
          "items.$": "$.items"
        }
      },
      "ResultPath": "$.inventoryResult",
      "Retry": [
        {
          "ErrorEquals": ["Lambda.ServiceException"],
          "IntervalSeconds": 2,
          "MaxAttempts": 3,
          "BackoffRate": 2
        }
      ],
      "Catch": [
        {
          "ErrorEquals": ["States.ALL"],
          "Next": "InventoryFailed",
          "ResultPath": "$.errorInfo"
        }
      ],
      "Next": "InventoryChoice"
    },
    "InventoryChoice": {
      "Type": "Choice",
      "Choices": [
        {
          "Variable": "$.inventoryResult.Payload.success",
          "BooleanEquals": true,
          "Next": "SendConfirmation"
        }
      ],
      "Default": "InventoryFailed"
    },
    "SendConfirmation": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-send-notification:live",
        "Payload": {
          "type": "order_confirmation",
          "orderId.$": "$.orderId",
          "customerId.$": "$.customerId"
        }
      },
      "ResultPath": "$.notificationResult",
      "End": true
    },
    "PaymentFailed": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-send-notification:live",
        "Payload": {
          "type": "payment_failed",
          "orderId.$": "$.orderId"
        }
      },
      "Next": "OrderFailed"
    },
    "InventoryFailed": {
      "Type": "Task",
      "Resource": "arn:aws:states:::lambda:invoke",
      "Parameters": {
        "FunctionName": "techno-lambda-send-notification:live",
        "Payload": {
          "type": "system_error",
          "orderId.$": "$.orderId"
        }
      },
      "Next": "OrderFailed"
    },
    "OrderFailed": {
      "Type": "Fail",
      "Error": "OrderProcessingFailed",
      "Cause": "Order processing failed"
    }
  }
}