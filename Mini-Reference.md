<table>
<tr>
    <th>Statement</th> <th>Combinatorial</th> <th>Sequential</th>
</tr>

<tr>
    <td>If</td>
    <td>
        <pre><code>to_assign <=
    expr_1 when bool_expr_1
    else expr_2 when bool_expr_2
    else expr_else;</code></pre>
    </td>
    <td>
        <pre><code>if bool_expr_1 then
    to_assign <= expr_1;
elsif bool_expr_2 then
    to_assign <= expr_2;
else
    to_assign <= expr_else;
end if;</code></pre>
    </td>
</tr>

<tr>
    <td>Switch</td>
    <td>
        <pre><code>with to_switch select to_assign <=
    assign_expr_1 when case_1,
    assign_expr_2 when case_2 | case_3,
    assign_expr_n when others;</code></pre>
    </td>
    <td>
        <pre><code>case to_switch is
    when case_1 =>
        to_assign <= assign_expr_1;
    when case_2 | case_3 =>
        to_assign <= assign_expr_2;
    when others =>
        null;
end case;</code></pre>
    </td>
</tr>
</table>
