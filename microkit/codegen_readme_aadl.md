# platform::ZCU102.Impl

## AADL Architecture
![arch.png](../diagrams/arch.png)
|System: [platform::ZCU102.Impl]()|
|:--|

|Thread: SW::ArduPilot.Impl |
|:--|
|Type: [ArduPilot](../sw.aadl#L621-L644)<br>Implementation: [ArduPilot.Impl](../sw.aadl#L645-L655)|
|Periodic : 100 ms|

|Thread: SW::RxFirewall.Impl |
|:--|
|Type: [RxFirewall](../sw.aadl#L100-L170)<br>Implementation: [RxFirewall.Impl](../sw.aadl#L171-L364)<br>
GUMBO: [Subclause](../sw.aadl#L179-L362)|
|Periodic : 100 ms|

|Thread: SW::TxFirewall.Impl |
|:--|
|Type: [TxFirewall](../sw.aadl#L399-L423)<br>Implementation: [TxFirewall.Impl](../sw.aadl#L424-L588)<br>
GUMBO: [Subclause](../sw.aadl#L433-L586)|
|Periodic : 100 ms|

|Thread: SW::LowLevelEthernetDriver.Impl |
|:--|
|Type: [LowLevelEthernetDriver](../sw.aadl#L39-L57)<br>Implementation: [LowLevelEthernetDriver.Impl](../sw.aadl#L58-L66)|
|Periodic : 100 ms|


## Rust Code

[Microkit System Description](microkit.system)

### Behavior Code
#### ArduPilot: SW::ArduPilot.Impl

 - **Entry Points**



#### RxFirewall: SW::RxFirewall.Impl

 - **Entry Points**

    Initialize: [Rust](crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L25-L31)

    TimeTriggered: [Rust](crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L33-L119)


 - **APIs**

     <table>
     <tr><th colspan=3>Ports</th></tr>
     <tr><td>EthernetFramesRxIn0</td>
     <td><a href=../sw.aadl#L103-L103>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L169-L182>Rust API</a></td>
     <tr><td>EthernetFramesRxIn1</td>
     <td><a href=../sw.aadl#L104-L104>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L183-L196>Rust API</a></td>
     <tr><td>EthernetFramesRxIn2</td>
     <td><a href=../sw.aadl#L105-L105>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L197-L210>Rust API</a></td>
     <tr><td>EthernetFramesRxIn3</td>
     <td><a href=../sw.aadl#L106-L106>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L211-L224>Rust API</a></td>
     <tr><td>EthernetFramesRxOut0</td>
     <td><a href=../sw.aadl#L107-L107>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L102-L117>Rust API</a></td>
     <tr><td>EthernetFramesRxOut1</td>
     <td><a href=../sw.aadl#L108-L108>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L118-L133>Rust API</a></td>
     <tr><td>EthernetFramesRxOut2</td>
     <td><a href=../sw.aadl#L109-L109>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L134-L149>Rust API</a></td>
     <tr><td>EthernetFramesRxOut3</td>
     <td><a href=../sw.aadl#L110-L110>Model</a></td>
     <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_api.rs#L150-L165>Rust API</a></td></table>

- **GUMBO**

    <table>
    <tr><th colspan=4>Compute</th></tr>
    <tr><td>guarantee hlr_05_rx0_can_send_arp</td>
    <td><a href=../sw.aadl#L302-L304>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L47-L49>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L205-L213>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_06_rx0_can_send_ipv4_tcp</td>
    <td><a href=../sw.aadl#L305-L307>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L51-L53>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L221-L229>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_13_rx0_can_send_ipv4_udp</td>
    <td><a href=../sw.aadl#L308-L310>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L55-L57>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L237-L245>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_15_rx0_disallow</td>
    <td><a href=../sw.aadl#L311-L313>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L59-L61>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L253-L260>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_17_rx0_no_input</td>
    <td><a href=../sw.aadl#L314-L315>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L62-L64>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L268-L275>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_05_rx1_can_send_arp</td>
    <td><a href=../sw.aadl#L317-L319>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L64-L66>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L283-L291>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_06_rx1_can_send_ipv4_tcp</td>
    <td><a href=../sw.aadl#L320-L322>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L68-L70>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L299-L307>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_13_rx1_can_send_ipv4_udp</td>
    <td><a href=../sw.aadl#L323-L325>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L72-L74>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L315-L323>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_15_rx1_disallow</td>
    <td><a href=../sw.aadl#L326-L328>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L76-L78>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L331-L338>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_17_rx1_no_input</td>
    <td><a href=../sw.aadl#L329-L330>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L79-L81>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L346-L353>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_05_rx2_can_send_arp</td>
    <td><a href=../sw.aadl#L332-L334>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L81-L83>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L361-L369>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_06_rx2_can_send_ipv4_tcp</td>
    <td><a href=../sw.aadl#L335-L337>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L85-L87>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L377-L385>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_13_rx2_can_send_ipv4_udp</td>
    <td><a href=../sw.aadl#L338-L340>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L89-L91>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L393-L401>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_15_rx2_disallow</td>
    <td><a href=../sw.aadl#L341-L343>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L93-L95>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L409-L416>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_17_rx2_no_input</td>
    <td><a href=../sw.aadl#L344-L345>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L96-L98>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L424-L431>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_05_rx3_can_send_arp</td>
    <td><a href=../sw.aadl#L347-L349>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L98-L100>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L439-L447>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_06_rx3_can_send_ipv4_tcp</td>
    <td><a href=../sw.aadl#L350-L352>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L102-L104>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L455-L463>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_13_rx3_can_send_ipv4_udp</td>
    <td><a href=../sw.aadl#L353-L355>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L106-L108>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L471-L479>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_15_rx3_disallow</td>
    <td><a href=../sw.aadl#L356-L358>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L110-L112>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L487-L494>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_17_rx3_no_input</td>
    <td><a href=../sw.aadl#L359-L360>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L113-L115>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L502-L509>GUMBOX</a></td>
    </tr></table>
    <table>
    <tr><th colspan=4>GUMBO Methods</th></tr>
    <tr><td>TCP_ALLOWED_PORTS</td>
    <td><a href=../sw.aadl#L188-L188>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L135-L138>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L17-L20>GUMBOX</a></td>
    </tr>
    <tr><td>UDP_ALLOWED_PORTS</td>
    <td><a href=../sw.aadl#L190-L190>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L140-L143>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L22-L25>GUMBOX</a></td>
    </tr>
    <tr><td>two_bytes_to_u16</td>
    <td><a href=../sw.aadl#L193-L194>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L145-L150>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L27-L32>GUMBOX</a></td>
    </tr>
    <tr><td>frame_is_wellformed_eth2</td>
    <td><a href=../sw.aadl#L196-L197>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L152-L155>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L34-L37>GUMBOX</a></td>
    </tr>
    <tr><td>valid_frame_ethertype</td>
    <td><a href=../sw.aadl#L199-L200>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L157-L161>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L39-L43>GUMBOX</a></td>
    </tr>
    <tr><td>valid_frame_dst_addr</td>
    <td><a href=../sw.aadl#L202-L208>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L163-L171>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L45-L53>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv4</td>
    <td><a href=../sw.aadl#L210-L211>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L173-L177>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L55-L59>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv6</td>
    <td><a href=../sw.aadl#L213-L214>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L179-L183>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L61-L65>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_arp</td>
    <td><a href=../sw.aadl#L216-L217>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L185-L189>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L67-L71>GUMBOX</a></td>
    </tr>
    <tr><td>arp_has_ipv4</td>
    <td><a href=../sw.aadl#L219-L220>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L191-L195>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L73-L77>GUMBOX</a></td>
    </tr>
    <tr><td>arp_has_ipv6</td>
    <td><a href=../sw.aadl#L222-L223>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L197-L201>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L79-L83>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_ptype</td>
    <td><a href=../sw.aadl#L225-L226>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L203-L206>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L85-L88>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_op</td>
    <td><a href=../sw.aadl#L228-L229>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L208-L213>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L90-L95>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_htype</td>
    <td><a href=../sw.aadl#L231-L232>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L215-L219>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L97-L101>GUMBOX</a></td>
    </tr>
    <tr><td>wellformed_arp_frame</td>
    <td><a href=../sw.aadl#L234-L235>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L221-L225>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L103-L107>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_length</td>
    <td><a href=../sw.aadl#L237-L238>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L227-L230>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L109-L112>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_protocol</td>
    <td><a href=../sw.aadl#L240-L250>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L232-L244>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L114-L126>GUMBOX</a></td>
    </tr>
    <tr><td>wellformed_ipv4_frame</td>
    <td><a href=../sw.aadl#L252-L253>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L246-L249>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L128-L131>GUMBOX</a></td>
    </tr>
    <tr><td>ipv4_is_tcp</td>
    <td><a href=../sw.aadl#L255-L256>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L251-L254>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L133-L136>GUMBOX</a></td>
    </tr>
    <tr><td>ipv4_is_udp</td>
    <td><a href=../sw.aadl#L258-L259>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L256-L259>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L138-L141>GUMBOX</a></td>
    </tr>
    <tr><td>tcp_is_valid_port</td>
    <td><a href=../sw.aadl#L261-L262>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L261-L264>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L143-L146>GUMBOX</a></td>
    </tr>
    <tr><td>udp_is_valid_port</td>
    <td><a href=../sw.aadl#L264-L265>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L266-L269>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L148-L151>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv4_tcp_on_allowed_port_quant</td>
    <td><a href=../sw.aadl#L267-L269>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L271-L274>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L153-L156>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv4_udp_on_allowed_port_quant</td>
    <td><a href=../sw.aadl#L271-L273>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L276-L279>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L158-L161>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp</td>
    <td><a href=../sw.aadl#L279-L280>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L281-L285>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L163-L167>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_tcp</td>
    <td><a href=../sw.aadl#L282-L283>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L287-L292>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L169-L174>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_udp</td>
    <td><a href=../sw.aadl#L285-L286>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L294-L299>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L176-L181>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_tcp_port</td>
    <td><a href=../sw.aadl#L288-L289>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L301-L304>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L183-L186>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_udp_port</td>
    <td><a href=../sw.aadl#L291-L292>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L306-L309>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L188-L191>GUMBOX</a></td>
    </tr>
    <tr><td>allow_outbound_frame</td>
    <td><a href=../sw.aadl#L294-L297>GUMBO</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/component/seL4_RxFirewall_RxFirewall_app.rs#L311-L315>Verus</a></td>
    <td><a href=crates/seL4_RxFirewall_RxFirewall/src/bridge/seL4_RxFirewall_RxFirewall_GUMBOX.rs#L193-L197>GUMBOX</a></td>
    </tr></table>


#### TxFirewall: SW::TxFirewall.Impl

 - **Entry Points**

    Initialize: [Rust](crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L25-L31)

    TimeTriggered: [Rust](crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L33-L111)


 - **APIs**

     <table>
     <tr><th colspan=3>Ports</th></tr>
     <tr><td>EthernetFramesTxIn0</td>
     <td><a href=../sw.aadl#L402-L402>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L169-L182>Rust API</a></td>
     <tr><td>EthernetFramesTxIn1</td>
     <td><a href=../sw.aadl#L403-L403>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L183-L196>Rust API</a></td>
     <tr><td>EthernetFramesTxIn2</td>
     <td><a href=../sw.aadl#L404-L404>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L197-L210>Rust API</a></td>
     <tr><td>EthernetFramesTxIn3</td>
     <td><a href=../sw.aadl#L405-L405>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L211-L224>Rust API</a></td>
     <tr><td>EthernetFramesTxOut0</td>
     <td><a href=../sw.aadl#L406-L406>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L102-L117>Rust API</a></td>
     <tr><td>EthernetFramesTxOut1</td>
     <td><a href=../sw.aadl#L407-L407>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L118-L133>Rust API</a></td>
     <tr><td>EthernetFramesTxOut2</td>
     <td><a href=../sw.aadl#L408-L408>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L134-L149>Rust API</a></td>
     <tr><td>EthernetFramesTxOut3</td>
     <td><a href=../sw.aadl#L409-L409>Model</a></td>
     <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_api.rs#L150-L165>Rust API</a></td></table>

- **GUMBO**

    <table>
    <tr><th colspan=4>Compute</th></tr>
    <tr><td>guarantee hlr_07_tx0_can_send_valid_arp</td>
    <td><a href=../sw.aadl#L538-L540>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L47-L49>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L168-L177>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_12_tx0_can_send_valid_ipv4</td>
    <td><a href=../sw.aadl#L541-L543>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L52-L54>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L185-L194>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_14_tx0_disallow</td>
    <td><a href=../sw.aadl#L544-L546>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L57-L59>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L202-L209>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_16_tx0_no_input</td>
    <td><a href=../sw.aadl#L547-L548>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L60-L62>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L217-L224>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_07_tx1_can_send_valid_arp</td>
    <td><a href=../sw.aadl#L550-L552>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L62-L64>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L232-L241>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_12_tx1_can_send_valid_ipv4</td>
    <td><a href=../sw.aadl#L553-L555>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L67-L69>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L249-L258>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_14_tx1_disallow</td>
    <td><a href=../sw.aadl#L556-L558>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L72-L74>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L266-L273>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_16_tx1_no_input</td>
    <td><a href=../sw.aadl#L559-L560>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L75-L77>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L281-L288>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_07_tx2_can_send_valid_arp</td>
    <td><a href=../sw.aadl#L562-L564>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L77-L79>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L296-L305>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_12_tx2_can_send_valid_ipv4</td>
    <td><a href=../sw.aadl#L565-L567>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L82-L84>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L313-L322>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_14_tx2_disallow</td>
    <td><a href=../sw.aadl#L568-L570>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L87-L89>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L330-L337>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_16_tx2_no_input</td>
    <td><a href=../sw.aadl#L571-L572>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L90-L92>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L345-L352>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_07_tx3_can_send_valid_arp</td>
    <td><a href=../sw.aadl#L574-L576>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L92-L94>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L360-L369>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_12_tx3_can_send_valid_ipv4</td>
    <td><a href=../sw.aadl#L577-L579>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L97-L99>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L377-L386>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_14_tx3_disallow</td>
    <td><a href=../sw.aadl#L580-L582>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L102-L104>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L394-L401>GUMBOX</a></td>
    </tr>
    <tr><td>guarantee hlr_16_tx3_no_input</td>
    <td><a href=../sw.aadl#L583-L584>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L105-L107>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L409-L416>GUMBOX</a></td>
    </tr></table>
    <table>
    <tr><th colspan=4>GUMBO Methods</th></tr>
    <tr><td>two_bytes_to_u16</td>
    <td><a href=../sw.aadl#L443-L444>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L127-L132>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L17-L22>GUMBOX</a></td>
    </tr>
    <tr><td>frame_is_wellformed_eth2</td>
    <td><a href=../sw.aadl#L446-L447>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L134-L137>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L24-L27>GUMBOX</a></td>
    </tr>
    <tr><td>valid_frame_ethertype</td>
    <td><a href=../sw.aadl#L449-L450>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L139-L143>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L29-L33>GUMBOX</a></td>
    </tr>
    <tr><td>valid_frame_dst_addr</td>
    <td><a href=../sw.aadl#L452-L458>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L145-L153>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L35-L43>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv4</td>
    <td><a href=../sw.aadl#L460-L461>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L155-L159>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L45-L49>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_ipv6</td>
    <td><a href=../sw.aadl#L463-L464>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L161-L165>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L51-L55>GUMBOX</a></td>
    </tr>
    <tr><td>frame_has_arp</td>
    <td><a href=../sw.aadl#L466-L467>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L167-L171>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L57-L61>GUMBOX</a></td>
    </tr>
    <tr><td>arp_has_ipv4</td>
    <td><a href=../sw.aadl#L469-L470>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L173-L177>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L63-L67>GUMBOX</a></td>
    </tr>
    <tr><td>arp_has_ipv6</td>
    <td><a href=../sw.aadl#L472-L473>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L179-L183>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L69-L73>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_ptype</td>
    <td><a href=../sw.aadl#L475-L476>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L185-L188>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L75-L78>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_op</td>
    <td><a href=../sw.aadl#L478-L479>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L190-L195>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L80-L85>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp_htype</td>
    <td><a href=../sw.aadl#L481-L482>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L197-L201>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L87-L91>GUMBOX</a></td>
    </tr>
    <tr><td>wellformed_arp_frame</td>
    <td><a href=../sw.aadl#L484-L485>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L203-L207>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L93-L97>GUMBOX</a></td>
    </tr>
    <tr><td>ipv4_length</td>
    <td><a href=../sw.aadl#L487-L488>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L209-L212>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L99-L102>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_length</td>
    <td><a href=../sw.aadl#L490-L491>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L214-L217>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L104-L107>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4_protocol</td>
    <td><a href=../sw.aadl#L493-L503>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L219-L231>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L109-L121>GUMBOX</a></td>
    </tr>
    <tr><td>wellformed_ipv4_frame</td>
    <td><a href=../sw.aadl#L505-L506>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L233-L236>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L123-L126>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv6</td>
    <td><a href=../sw.aadl#L513-L514>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L238-L241>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L128-L131>GUMBOX</a></td>
    </tr>
    <tr><td>valid_arp</td>
    <td><a href=../sw.aadl#L516-L517>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L243-L247>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L133-L137>GUMBOX</a></td>
    </tr>
    <tr><td>valid_ipv4</td>
    <td><a href=../sw.aadl#L519-L520>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L249-L253>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L139-L143>GUMBOX</a></td>
    </tr>
    <tr><td>valid_output_arp_size</td>
    <td><a href=../sw.aadl#L522-L523>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L255-L258>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L145-L148>GUMBOX</a></td>
    </tr>
    <tr><td>valid_output_ipv4_size</td>
    <td><a href=../sw.aadl#L525-L526>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L260-L265>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L150-L155>GUMBOX</a></td>
    </tr>
    <tr><td>allow_outbound_frame</td>
    <td><a href=../sw.aadl#L528-L530>GUMBO</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/component/seL4_TxFirewall_TxFirewall_app.rs#L267-L270>Verus</a></td>
    <td><a href=crates/seL4_TxFirewall_TxFirewall/src/bridge/seL4_TxFirewall_TxFirewall_GUMBOX.rs#L157-L160>GUMBOX</a></td>
    </tr></table>


#### LowLevelEthernetDriver: SW::LowLevelEthernetDriver.Impl

 - **Entry Points**

    Initialize: [Rust](crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/component/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_app.rs#L22-L28)

    TimeTriggered: [Rust](crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/component/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_app.rs#L30-L36)


 - **APIs**

     <table>
     <tr><th colspan=3>Ports</th></tr>
     <tr><td>EthernetFramesTx0</td>
     <td><a href=../sw.aadl#L47-L47>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L169-L182>Rust API</a></td>
     <tr><td>EthernetFramesTx1</td>
     <td><a href=../sw.aadl#L48-L48>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L183-L196>Rust API</a></td>
     <tr><td>EthernetFramesTx2</td>
     <td><a href=../sw.aadl#L49-L49>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L197-L210>Rust API</a></td>
     <tr><td>EthernetFramesTx3</td>
     <td><a href=../sw.aadl#L50-L50>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L211-L224>Rust API</a></td>
     <tr><td>EthernetFramesRx0</td>
     <td><a href=../sw.aadl#L43-L43>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L102-L117>Rust API</a></td>
     <tr><td>EthernetFramesRx1</td>
     <td><a href=../sw.aadl#L44-L44>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L118-L133>Rust API</a></td>
     <tr><td>EthernetFramesRx2</td>
     <td><a href=../sw.aadl#L45-L45>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L134-L149>Rust API</a></td>
     <tr><td>EthernetFramesRx3</td>
     <td><a href=../sw.aadl#L46-L46>Model</a></td>
     <td><a href=crates/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver/src/bridge/seL4_LowLevelEthernetDriver_LowLevelEthernetDriver_api.rs#L150-L165>Rust API</a></td></table>


