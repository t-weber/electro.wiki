[⇱ Home](Home)


## Combinational vs. Sequential Statements


### VHDL
<table>
<tr>
    <th>Statement</th> <th>Combinational</th> <th>Sequential</th>
</tr>

<tr>
    <td>Conditional</td>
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

<tr>
    <td>Loop</td>
    <td> </td>
    <td>
        <pre><code>for idx in 0 to N loop
    -- ...
end loop;</code></pre>
    </td>
</tr>
</table>


### SV
<table>
<tr>
    <th>Statement</th> <th>Combinational</th> <th>Sequential</th>
</tr>

<tr>
    <td>Conditional</td>
    <td>
        <pre><code>assign to_assign =
    bool_expr_1 ? expr_1 :
    bool_expr_2 ? expr_2 :
    expr_else;</code></pre>
    </td>
    <td>
        <pre><code>if(bool_expr_1)
    to_assign <= expr_1;
else if(bool_expr_2)
    to_assign <= expr_2;
else
    to_assign <= expr_else;
</code></pre>
    </td>
</tr>

<tr>
    <td>Switch</td>
    <td> </td>
    <td>
        <pre><code>case(to_switch)
    case_1:
        to_assign <= assign_expr_1;
    case_2, case_3:
        to_assign <= assign_expr_2;
    default:
        ;
endcase</code></pre>
    </td>
</tr>

<tr>
    <td>Loop</td>
    <td> </td>
    <td>
        <pre><code>for(logic [BITS : 0] idx = 0; idx < 2**BITS; ++idx)
begin
    // ...
end
</code></pre>
    </td>
</tr>
</table>



## Generate Statements

<table>
<tr>
    <th>Type</th> <th>VHDL</th> <th>SV</th>
</tr>

<tr>
    <td>Conditional</td>
    <td>
        <pre><code>gen_if : if PARAM = '1'
generate
    -- ...
end generate;
&nbsp;
gen_else : if PARAM = '0'
generate
    -- ...
end generate;</code></pre>
    </td>
    <td>
        <pre><code>generate
    if(PARAM) begin
        // ...
    end
    else begin
        // ...
    end
endgenerate</code></pre>
    </td>
</tr>

<tr>
    <td>Loop</td>
    <td>
        <pre><code>gen_label : for idx in 0 to N - 1
generate
    -- ...
end generate;</code></pre>
    </td>
    <td>
        <pre><code>genvar idx;
generate
    for(idx = 1; idx &lt; N; ++idx)
    begin : gen_label
        // ...
    end
endgenerate</code></pre>
    </td>
</tr>

<tr>
    <td>Switch</td>
    <td>
        <pre><code>gen_label : case PARAM
generate
    when "00" => sig <= '0';
    when "01" => sig <= '1';
    -- ...
    when others => sig <= '-';
end generate;</code></pre>
    </td>
    <td>
        <pre><code>generate
    case(PARAM)
        0: assign sig = 1'b0;
        1: assign sig = 1'b1;
        // ...
        default: assign sig = 1'bx;
    endcase
endgenerate</code></pre>
    </td>
</tr>

</table>



## Non-Synthesisable Statements

<table>
<tr>
    <th>Type</th> <th>VHDL</th> <th>SV</th>
</tr>

<tr>
    <td>Print</td>
    <td>
        <pre><code>report lf &
    "clk = " & std_logic'image(theclk) &
    ", state = " & t_state'image(state) &
    ", addr = 0x" & to_hstring(addr) &
    ", data = 0x" & to_hstring(data) &
    " = 0b" & to_string(data);</code></pre>
    </td>
    <td>
        <pre><code>$display("clk = %b, ", theclk, 
    "state = %s, ", state.name(),
    "addr = 0x%h, ", addr,
    "data = 0x%h = 0b%b", data, data);</code></pre>
    </td>
</tr>

<tr>
    <td>Assert</td>
    <td>
        <pre><code>assert val1 = val2
    report "Invalid value." severity error;</code></pre>
    </td>
    <td>
        <pre><code>assert(val1 == val2)
    else $error("Invalid value.");</code></pre>
    </td>
</tr>

</table>
