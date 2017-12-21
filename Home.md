Welcome to the rails101-12 wiki!
1. 关键点---路径
```
  <% @groups.each do |group| %>
      <tr>
        <td><%= group.title %></td>
        <td><%= simple_format(group.description) %></td>
        <td><%= group.user.email %></td>
        <td><%= group.released_on %></td>
        <td><%= link_to("文章集合", group.url_address) %></td>
        <td>
            <a href="<%= group.url_address %>" target="view_window">文章集合</a>
            <a href="http://courses.growthschool.com/courses/rails-101/" target=_new>xdite</a>
        </td>
     </tr>
   <% end %>

```
备注：
1）
`group.url_address`如果填入： `account/posts/`, 就会跳转到account_posts 的首页。 或者写成 `http://localhost:3000/account/posts`
2）
`group.url_address`如果填入： `https://####`, 就会跳转到外网。