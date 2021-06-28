## License Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>record</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#record-object" rel="noreferrer noopener" target="_blank"><span>record object</span></a></td>
         <td>record of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>client</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#client-object" rel="noreferrer noopener" target="_blank"><span>client object</span></a></td>
         <td>client of the license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>product</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#product-object" rel="noreferrer noopener" target="_blank"><span>product object</span></a></td>
         <td>product of license</td>
         <td>true</td>
      </tr>
      <tr>
         <td>information</td>
         <td><a class="anchor-3Z-8Bb link-3NP4-r" href="https://github.com/Reflexian/ReflexianAPI/wiki/Licenses#information-object" rel="noreferrer noopener" target="_blank"><span>information object</span></a></td>
         <td>information for the license</td>
         <td>true</td>
      </tr>
    </tbody>
</table>   


### Record Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>blacklisted</td>
         <td>boolean</td>
         <td>if the license is blacklisted / expired</td>
         <td>true</td>
      </tr>
      <tr>
         <td>blacklistedReason</td>
         <td>string</td>
         <td>reason why the license is blacklisted</td>
         <td>true</td>
      </tr>

  </tbody>
</table>

### Client Object
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>discordId</td>
         <td>number</td>
         <td>id of the client's discord</td>
         <td>false</td>
      </tr>
      <tr>
         <td>minecraftUuid</td>
         <td>string</td>
         <td>uuid of the client's minecraft account</td>
         <td>false</td>
      </tr> 
      <tr>
         <td>discordTag</td>
         <td>string</td>
         <td>username and numbers of the client's discord account</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Product Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>type</td>
         <td>string</td>
         <td>type of product, can be anything</td>
         <td>true</td>
      </tr>
      <tr>
         <td>description</td>
         <td>string</td>
         <td>description of product</td>
         <td>true</td>
      </tr> 
      <tr>
         <td>version</td>
         <td>string</td>
         <td>version of product</td>
         <td>true</td>
      </tr>  
      <tr>
         <td>dateStart</td>
         <td>long</td>
         <td>time in epoch when the license becomes valid</td>
         <td>false</td>
      </tr>
      <tr>
         <td>dateEnd</td>
         <td>long</td>
         <td>time in epoch when the license becomes void</td>
         <td>false but requires dateStart</td>
      </tr>
      <tr>
         <td>pricing</td>
         <td>pricing object</td>
         <td>the pricing object for license</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Information Object
<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>type</td>
         <td>object</td>
         <td>any additional information, may be anything</td>
         <td>false</td>
      </tr>
    </tbody>
</table>

### Pricing Object

<table>
   <thead>
      <tr>
         <th scope="col">Field</th>
         <th scope="col">Type</th>
         <th scope="col">Description</th>
         <th scope="col">Required</th>
      </tr>
   </thead>
   <tbody>
      <tr>
         <td>price</td>
         <td>double</td>
         <td>cost for product</td>
         <td>true</td>
      </tr>
      <tr>
         <td>currency</td>
         <td>string</td>
         <td>currency slug</td>
         <td>true</td>
      </tr>
      <tr>
         <td>method</td>
         <td>string</td>
         <td>payment method</td>
         <td>true</td>
      </tr>
    </tbody>
</table>