# WIP

# System context
![image](https://github.com/soat-fiap/FIAP.TechChallenge.ByteMeBurger/assets/9323529/a3f7b94e-29c8-49a8-92b0-e1f5c4a11985)

# Container
![image](https://github.com/soat-fiap/FIAP.TechChallenge.ByteMeBurger/assets/9323529/1403e3de-ed66-4cac-9a03-383148702732)

# Component
![image](https://github.com/soat-fiap/FIAP.TechChallenge.ByteMeBurger/assets/9323529/5497a0cd-d929-4267-bd74-958fd11956ff)

# structurizr

To Edit, go to [https://structurizr.com/dsl](https://structurizr.com/dsl) 
<details>
  <summary>DSL Code</summary>


  ```
!const ORGANISATION_NAME "Byte Me Burger"
!const GROUP_NAME "Byte Me Burger"

workspace {

    model {
        customer = person "Customer" {
            tags "Customer"
        }
        ccAssistant = person "Customer Care Assistant"
        cooker = person "Cooker"
        mercadoPago = softwareSystem "Mercado Pago" {
            tags "External System"
            description "Description"
        }

        notification = softwareSystem "Notification Service" {
            tags "External System"
            description "Notification Service"
        }

        group "${GROUP_NAME}" {

            selfServiceSystem = softwareSystem "${ORGANISATION_NAME} - Self Service" {

                vendingMachine = container "Self Service Vending Machine" "Description."{
                    tags "Web Browser"
                    customer -> this "Places an order"
                }
                kds = container "Kitchen Display System" {
                    tags "Mobile App"
                    cooker -> this "Updates order Status"
                    ccAssistant -> this "Set order Status as Completed"
                }
                menuManagementSystem = container "Menu Management System" {
                    tags "Web Browser"
                    ccAssistant -> this "Manages menu items"
                }
                webApi = container "Web API" {
                    technology "C# WepApi"
                    vendingMachine -> this "Makes HTTP calls to"

                    group "Inbound Adapters" {

                        orderController = component "Order Controller" {
                            kds -> this "Makes HTTP calls to"
                            vendingMachine -> this "Makes HTTP calls to"
                        }
                        customerController = component "Customer Controller" {
                            vendingMachine -> this "Makes HTTP calls to"
                        }

                        productController = component "Product Controller" {
                            menuManagementSystem -> this "Makes HTTP calls to"
                            vendingMachine -> this "Makes HTTP calls to"
                        }

                        paymentController = component "Payment Controller" {
                            vendingMachine -> this "Makes HTTP calls to"
                        }
                    }

                    group "Inbound Ports"  {

                        orderService = component "Order Service" {
                            orderController -> this "Uses"
                        }
                        customerService = component "Customer Service" {
                            customerController -> this "Uses"
                        }
                        productService = component "Product Service" {
                            productController -> this "Uses"
                        }
                        paymentServiceInterface = component "Payment Service" {
                            paymentController -> this "Uses"
                        }
                    }

                     group "Outbound Ports" {
                        orderRepository = component "Order Repository" {
                            technology "C# Interface"
                            orderService -> this
                        }
                        customerRepository = component "Customer Repository" {
                            customerService -> this
                            technology "C# Interface"
                        }
                        productRepository = component "Product Repository" {
                            productService -> this
                            technology "C# Interface"
                        }
                    }

                    group "Infrastructure/Outbound Adapters" {
                        mongoDBAdapter = component "MongoDB Repository Implementation" {
                            orderRepository -> this
                            customerRepository -> this
                            productRepository -> this
                        }
                        paymentService = component "Payment Service implementation" {
                            paymentServiceInterface -> this
                        }

                    }

                  paymentService -> mercadoPago
                }
```
</details>
