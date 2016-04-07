LoginBinding.doLogin( User )

<pre><code><soapenv:Envelope xmlns:soapenv="http://schemas.xmlsoap.org/soap/envelope/" xmlns:ws="http://schemas.clkio.com" xmlns:log="http://schemas.clkio.com/login" xmlns:user="http://schemas.clkio.com/user">
   <soapenv:Header/>
   <soapenv:Body>
      <ws:doLoginRequest>
         <log:user>
            <user:email>jean.villete@gmail.com</user:email>
            <user:password>jeanvillete</user:password>
            <user:locale>pt_br</user:locale>
         </log:user>
      </ws:doLoginRequest>
   </soapenv:Body>
</soapenv:Envelope></pre></code>