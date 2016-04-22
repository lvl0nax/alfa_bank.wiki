# API methods of Alfa Bank:

## register_order

### Required Params: 
        :order_number, :amount, :return_url


## preauth_register_order

### Required Params: 
        :order_number, :amount, :return_url


## finish_order

### Required Params: 
        :order_id, :amount


## order_status:

### Required Params: 
        :order_id


## extend_request_order_status:

### Required Params: 
        :order_id


## reverse_order_payment:

### Required Params: 
        :order_id


## refund_order_sum:

### Required Params: 
        :order_id, :amount


## check_3ds:

### Required Params: 
        :pan


## adds_params_to_order:

### Required Params: 
        :order_id, :params


## payment_statistic:

### Required Params: 
        :size, :from, :to, :transaction_states, :merchants


## payment_to_otherway:

### Required Params: 
        :mdorder, :payment_way


## binding_payment:

### Required Params: 
        :order_id, :binding_id


## unbind_card:

### Required Params: 
       :binding_id


## bind_card:

### Required Params: 
        :binding_id


## extend_binding:

### Required Params: 
        :binding_id, :new_expiry


## binding_list:

### Required Params: 
        :client_id