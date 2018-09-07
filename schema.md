# Database Schema
## `users`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>username</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>email</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>profile_url</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>img_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>password_digest</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>session_token</td>
      <td>string</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>index on username, unique: true</li>
  <li>index on session_token, unique: true</li>
</ul>

## `reviews`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>body</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>author_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>business_id</td>
      <td>integer</td>
      <td>not null, indexed, foreign key</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>author_id references users</li>
  <li>index on artist_id</li>
  <li>business_id references businesses</li>
  <li>index on business_id</li>
</ul>

## `business pages`
<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>title</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>rating</td>
      <td>integer</td>
      <td>not null, 1 to 5</td>
    </tr>
    <tr>
      <td>business_info</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>hours</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>body</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>

## `map`

<table>
  <thead>
    <tr>
      <th>Column</th>
      <th>Data Type</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>id</td>
      <td>integer</td>
      <td>not null, primary key</td>
    </tr>
    <tr>
      <td>business_id</td>
      <td>integer</td>
      <td>not null, indexed, unique</td>
    </tr>
    <tr>
      <td>body</td>
      <td>text</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>address</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>phone</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>web_url</td>
      <td>string</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>created_at</td>
      <td>datetime</td>
      <td>not null</td>
    </tr>
    <tr>
      <td>updated_at</td>
      <td>string</td>
      <td>not null</td>
    </tr>
  </tbody>
</table>
<ul>
  <li>business_id references users</li>
  <li>index on business_id, unique: true</li>
</ul>
  

