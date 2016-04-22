**register_order**

      GEM params            AlfaBank params

      order_number:         :orderNumber,
      user_name:            :userName,
      password:             :password,
      return_url:           :returnUrl,
      amount:               :amount,
      currency:             :currency,
      language:             :language,
      description:          :description,
      page_view:            :pageView,
      merchant_login:       :merchantLogin,
      json_params:          :jsonParams,
      session_timeout_secs: :sessionTimeoutSecs,
      expiration_date:      :expirationDate,
      client_id:            :clientId,
      fail_url:             :failUrl,
      binding_id:           :bindingId


**preauth_register_order**

      GEM params            AlfaBank params

      order_number:         :orderNumber,
      user_name:            :userName,
      password:             :password,
      return_url:           :returnUrl,
      fail_url:             :failUrl,
      amount:               :amount,
      currency:             :currency,
      language:             :language,
      description:          :description,
      page_view:            :pageView,
      merchant_login:       :merchantLogin,
      json_params:          :jsonParams,
      session_timeout_secs: :sessionTimeoutSecs,
      expiration_date:      :expirationDate,
      client_id:            :clientId,
      binding_id:           :bindingId


**finish_order**

      GEM params      AlfaBank params

      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      amount:         :amount


**order_status**

      GEM params      AlfaBank params

      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      language:       :language


**extend_request_order_status**

      GEM params      AlfaBank params

      order_number:   :orderNumber,
      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      language:       :language


**reverse_order_payment**

      GEM params      AlfaBank params

      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      language:       :language


**refund_order_sum**

      GEM params      AlfaBank params

      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      amount:         :amount


**check_3ds**

      GEM params            AlfaBank params

      user_name:      :userName,
      pan:            :pan,
      password:       :password


**adds_params_to_order**

      GEM params            AlfaBank params

      order_id:       :orderId,
      user_name:      :userName,
      password:       :password,
      params:         :params,
      language:       :language


**payment_statistic**
  
      GEM params       AlfaBank params

      user_name:      :userName,
      password:       :password,
      language:       :language,
      page:           :page,
      size:           :size,
      from:           :from,
      to:             :to,
      marchants:      :marchants


**payment_to_otherway**

      GEM params      AlfaBank params

      order_number:   :MDORDER,
      user_name:      :userName,
      password:       :password,
      language:       :language,
      payment_way:    :paymentWay


**binding_payment**

      GEM params     AlfaBank params

      order_number:   :mdOrder,
      user_name:      :userName,
      password:       :password,
      cvc:            :cvc,
      language:       :language,
      binding_id:     :bindingId


**unbind_card**

      GEM params      AlfaBank params

      user_name:      :userName,
      password:       :password,
      binding_id:     :bindingId


**bind_card**

      GEM params      AlfaBank params

      user_name:      :userName,
      password:       :password,
      binding_id:     :bindingId


**extend_binding**

      GEM params      AlfaBank params

      user_name:      :userName,
      password:       :password,
      new_expiry:     :newExpiry,
      language:       :language,
      binding_id:     :bindingId


**binding_list**

      GEM params      AlfaBank params

      user_name:      :userName,
      password:       :password,
      client_id:      :clientId