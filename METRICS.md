# Solace Cloud — Available Prometheus Metrics

> 286 metrics forwarded via Solace Cloud Insights → OTel Collector → Prometheus.
> Last updated: 2026-06-09

---

## Table of Contents

- [Client Global Stats](#client-global-stats)
- [Derived Metrics](#derived-metrics)
- [Message Spool](#message-spool)
- [Message VPN](#message-vpn)
- [Queues](#queues)
- [VPN Stats](#vpn-stats)
- [VPN Connections & Limits](#vpn-connections--limits)
- [Kafka](#kafka)
- [Redundancy](#redundancy)
- [System / Infrastructure](#system--infrastructure)
- [OTel Collector Self-Metrics](#otel-collector-self-metrics)

---

## Client Global Stats

| Metric | Description |
|--------|-------------|
| `solace_client_global_stats_client_data_bytes_received` | Total data bytes received from clients |
| `solace_client_global_stats_client_data_bytes_sent` | Total data bytes sent to clients |
| `solace_client_global_stats_client_data_messages_received` | Total data messages received |
| `solace_client_global_stats_client_data_messages_sent` | Total data messages sent |
| `solace_client_global_stats_client_direct_bytes_received` | Direct bytes received |
| `solace_client_global_stats_client_direct_bytes_sent` | Direct bytes sent |
| `solace_client_global_stats_client_direct_messages_received` | Direct messages received |
| `solace_client_global_stats_client_direct_messages_sent` | Direct messages sent |
| `solace_client_global_stats_client_non_persistent_bytes_received` | Non-persistent bytes received |
| `solace_client_global_stats_client_non_persistent_bytes_sent` | Non-persistent bytes sent |
| `solace_client_global_stats_client_non_persistent_messages_received` | Non-persistent messages received |
| `solace_client_global_stats_client_non_persistent_messages_sent` | Non-persistent messages sent |
| `solace_client_global_stats_client_persistent_bytes_received` | Persistent (guaranteed) bytes received |
| `solace_client_global_stats_client_persistent_bytes_sent` | Persistent (guaranteed) bytes sent |
| `solace_client_global_stats_client_persistent_messages_received` | Persistent messages received |
| `solace_client_global_stats_client_persistent_messages_sent` | Persistent messages sent |
| `solace_client_global_stats_current_egress_byte_rate_per_second` | Current egress byte rate (bytes/s) |
| `solace_client_global_stats_current_egress_direct_rate_per_second` | Current egress direct message rate (msg/s) |
| `solace_client_global_stats_current_egress_nonpersistent_rate_per_second` | Current egress non-persistent rate (msg/s) |
| `solace_client_global_stats_current_egress_persistent_rate_per_second` | Current egress persistent rate (msg/s) |
| `solace_client_global_stats_current_egress_rate_per_second` | Current total egress rate (msg/s) |
| `solace_client_global_stats_current_ingress_byte_rate_per_second` | Current ingress byte rate (bytes/s) |
| `solace_client_global_stats_current_ingress_direct_rate_per_second` | Current ingress direct rate (msg/s) |
| `solace_client_global_stats_current_ingress_nonpersistent_rate_per_second` | Current ingress non-persistent rate (msg/s) |
| `solace_client_global_stats_current_ingress_persistent_rate_per_second` | Current ingress persistent rate (msg/s) |
| `solace_client_global_stats_current_ingress_rate_per_second` | Current total ingress rate (msg/s) |
| `solace_client_global_stats_current_login_req_received_rate_per_second` | Login request rate (req/s) |
| `solace_client_global_stats_current_login_rsp_sent_rate_per_second` | Login response rate (rsp/s) |
| `solace_client_global_stats_egress_discards_total_egress_discards` | Total egress discards |
| `solace_client_global_stats_ingress_discards_total_ingress_discards` | Total ingress discards |
| `solace_client_global_stats_ssl_stats_current_egress_ssl_rate_per_second` | Current egress SSL rate (msg/s) |
| `solace_client_global_stats_ssl_stats_current_ingress_ssl_rate_per_second` | Current ingress SSL rate (msg/s) |
| `solace_client_global_stats_total_clients` | Total client connections (including disconnected) |
| `solace_client_global_stats_total_clients_connected` | Currently connected clients |
| `solace_client_global_stats_total_clients_connected_service_mqtt` | Connected clients via MQTT |
| `solace_client_global_stats_total_clients_connected_service_rest` | Connected clients via REST |
| `solace_client_global_stats_total_clients_connected_service_smf` | Connected clients via SMF |
| `solace_client_global_stats_total_clients_connected_service_web` | Connected clients via WebSocket |
| `solace_client_global_stats_total_clients_connected_with_compression` | Clients using compression |
| `solace_client_global_stats_total_clients_connected_with_ssl` | Clients using SSL/TLS |
| `solace_client_global_stats_zip_stats_current_egress_compressed_rate_per_second` | Compressed egress rate (bytes/s) |
| `solace_client_global_stats_zip_stats_current_egress_uncompressed_rate_per_second` | Uncompressed egress rate (bytes/s) |
| `solace_client_global_stats_zip_stats_current_ingress_compressed_rate_per_second` | Compressed ingress rate (bytes/s) |
| `solace_client_global_stats_zip_stats_current_ingress_uncompressed_rate_per_second` | Uncompressed ingress rate (bytes/s) |

---

## Derived Metrics

| Metric | Description |
|--------|-------------|
| `solace_derived_metrics_agent_object_utilization_bridge` | Bridge object utilization % |
| `solace_derived_metrics_agent_object_utilization_cache_instance` | Cache instance utilization % |
| `solace_derived_metrics_agent_object_utilization_client_username` | Client username object utilization % |
| `solace_derived_metrics_agent_object_utilization_queue` | Queue object utilization % |
| `solace_derived_metrics_agent_object_utilization_rdp` | RDP object utilization % |
| `solace_derived_metrics_agent_object_utilization_topic_endpoint` | Topic endpoint object utilization % |
| `solace_derived_metrics_agent_object_utilization_vpn` | VPN object utilization % |
| `solace_derived_metrics_bridge_bridges_bridge_total_objects` | Total bridge objects |
| `solace_derived_metrics_broker_resource_utilization_egress_flow_utilization_percentage` | Broker egress flow utilization % |
| `solace_derived_metrics_broker_resource_utilization_endpoint_utilization_percentage` | Broker endpoint utilization % |
| `solace_derived_metrics_broker_resource_utilization_ingress_flow_utilization_percentage` | Broker ingress flow utilization % |
| `solace_derived_metrics_broker_resource_utilization_queue_subscription_utilization_percentage` | Queue subscription utilization % |
| `solace_derived_metrics_broker_resource_utilization_spool_utilization_percentage` | Broker spool utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_service_mqtt_utilization_percentage` | MQTT client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_service_rest_utilization_percentage` | REST client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_service_smf_utilization_percentage` | SMF client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_service_ssl_utilization_percentage` | SSL client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_service_web_utilization_percentage` | WebSocket client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_clients_connected_utilization_percentage` | Total client utilization % |
| `solace_derived_metrics_broker_resource_utilization_total_connections_service_ssl_utilization_percentage` | SSL connection utilization % |
| `solace_derived_metrics_broker_resource_utilization_transacted_session_utilization_percentage` | Transacted session utilization % |
| `solace_derived_metrics_broker_resource_utilization_transaction_utilization_percentage` | Transaction utilization % |
| `solace_derived_metrics_cache_instance_cache_instances_cache_instance_total_objects` | Total cache instance objects |
| `solace_derived_metrics_client_connection_authentication_client_cert_auth_enabled` | Client cert auth enabled (0/1) |
| `solace_derived_metrics_client_connection_authentication_internal_enabled` | Internal auth enabled (0/1) |
| `solace_derived_metrics_client_connection_authentication_kerberos_auth_enabled` | Kerberos auth enabled (0/1) |
| `solace_derived_metrics_client_connection_authentication_ldap_enabled` | LDAP auth enabled (0/1) |
| `solace_derived_metrics_client_connection_authentication_oauth_enabled` | OAuth enabled (0/1) |
| `solace_derived_metrics_client_slow_subscribers_client_total_objects` | Slow subscriber count |
| `solace_derived_metrics_client_username_client_usernames_client_username_total_objects` | Total client username objects |
| `solace_derived_metrics_client_username_resource_utilization_total_clients_smf_utilization_percentage` | SMF utilization % per client username |
| `solace_derived_metrics_client_username_resource_utilization_total_clients_utilization_percentage` | Total client utilization % per client username |
| `solace_derived_metrics_client_username_resource_utilization_total_clients_web_utilization_percentage` | Web client utilization % per client username |
| `solace_derived_metrics_client_username_resource_utilization_total_endpoints_utilization_percentage` | Endpoint utilization % per client username |
| `solace_derived_metrics_config_sync_up_or_disabled` | Config sync status (1=up or disabled) |
| `solace_derived_metrics_dmr_cluster_status` | DMR cluster status |
| `solace_derived_metrics_dmr_cluster_status_down` | DMR cluster down (0/1) |
| `solace_derived_metrics_dmr_link_status` | DMR link status |
| `solace_derived_metrics_dmr_link_status_down` | DMR link down (0/1) |
| `solace_derived_metrics_interface_status` | Network interface status |
| `solace_derived_metrics_management_connection_authentication_ldap_enabled` | Management LDAP auth enabled (0/1) |
| `solace_derived_metrics_management_connection_authentication_oauth_enabled` | Management OAuth enabled (0/1) |
| `solace_derived_metrics_message_spool_info_defrag_status_state` | Spool defrag state |
| `solace_derived_metrics_message_spool_is_ad_active` | AD spool active (0/1) |
| `solace_derived_metrics_message_spool_service_status` | Spool service status |
| `solace_derived_metrics_message_spool_standby_status` | Spool standby status |
| `solace_derived_metrics_message_vpn_operational_status` | VPN operational status |
| `solace_derived_metrics_message_vpn_rest_rest_delivery_points_rest_delivery_point_total_objects` | RDP total objects |
| `solace_derived_metrics_message_vpn_vpn_total_objects` | VPN total objects |
| `solace_derived_metrics_nab_resource_utilization_ad_cache_utilization_percentage` | AD cache utilization % |
| `solace_derived_metrics_post_status` | POST status |
| `solace_derived_metrics_queue_queues_queue_total_objects` | Total queue objects |
| `solace_derived_metrics_queue_reserved_queues_queue_total_objects` | Reserved queue objects |
| `solace_derived_metrics_queue_resource_utilization_spool_utilization_percentage` | Queue spool utilization % |
| `solace_derived_metrics_queues_unbound_and_enabled_with_messages` | Queues unbound, enabled, and holding messages |
| `solace_derived_metrics_redundancy_adb_links_status` | ADB redundancy link status |
| `solace_derived_metrics_redundancy_backup_is_local_active` | Backup node is local active (0/1) |
| `solace_derived_metrics_redundancy_is_local_active` | Local node is active (0/1) |
| `solace_derived_metrics_redundancy_is_service_active` | Service is active (0/1) |
| `solace_derived_metrics_redundancy_primary_is_local_active` | Primary node is local active (0/1) |
| `solace_derived_metrics_redundancy_up_or_disabled` | Redundancy up or disabled (0/1) |
| `solace_derived_metrics_topic_endpoint_topic_endpoints_topic_endpoint_total_objects` | Total topic endpoint objects |
| `solace_derived_metrics_vpn_replication_state` | VPN replication state |
| `solace_derived_metrics_vpn_replication_status` | VPN replication status |
| `solace_derived_metrics_vpn_replication_sync_eligible_downgrade` | Replication sync eligible downgrade |
| `solace_derived_metrics_vpn_replication_sync_eligible_reject` | Replication sync eligible reject |
| `solace_derived_metrics_vpn_resource_utilization_egress_flow_utilization_percentage` | VPN egress flow utilization % |
| `solace_derived_metrics_vpn_resource_utilization_ingress_flow_utilization_percentage` | VPN ingress flow utilization % |
| `solace_derived_metrics_vpn_resource_utilization_spool_utilization_percentage` | VPN spool utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_amqp_utilization_percentage` | VPN AMQP client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_mqtt_utilization_percentage` | VPN MQTT client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_rest_incoming_utilization_percentage` | VPN REST incoming client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_rest_outgoing_utilization_percentage` | VPN REST outgoing client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_smf_utilization_percentage` | VPN SMF client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_service_web_utilization_percentage` | VPN Web client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_clients_connected_utilization_percentage` | VPN total client utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_endpoint_utilization_percentage` | VPN endpoint utilization % |
| `solace_derived_metrics_vpn_resource_utilization_total_subscription_utilization_percentage` | VPN subscription utilization % |
| `solace_derived_metrics_vpn_resource_utilization_transacted_session_utilization_percentage` | VPN transacted session utilization % |
| `solace_derived_metrics_vpn_resource_utilization_transaction_utilization_percentage` | VPN transaction utilization % |
| `solace_derived_metrics_vpn_vpn_enabled` | VPN enabled (0/1) |
| `solace_derived_metrics_vpn_vpn_state` | VPN state |

---

## Message Spool

| Metric | Description |
|--------|-------------|
| `solace_message_spool_info_active_disk_partition_usage` | Active disk partition usage |
| `solace_message_spool_info_active_flow_count` | Active flow count |
| `solace_message_spool_info_browser_flow_count` | Browser flow count |
| `solace_message_spool_info_current_cache_usage` | Current cache usage |
| `solace_message_spool_info_current_persist_usage` | Current persistent spool usage |
| `solace_message_spool_info_defrag_est_fragmentation_percentage` | Estimated fragmentation % |
| `solace_message_spool_info_defrag_est_recoverable_space` | Estimated recoverable space |
| `solace_message_spool_info_delivered_unacked_msgs_utilization_percentage` | Delivered unacked messages utilization % |
| `solace_message_spool_info_disk_infos_disk_info_blocks` | Disk blocks total |
| `solace_message_spool_info_disk_infos_disk_info_used` | Disk blocks used |
| `solace_message_spool_info_flows_allowed` | Total flows allowed |
| `solace_message_spool_info_inactive_flow_count` | Inactive flow count |
| `solace_message_spool_info_ingress_flow_count` | Ingress flow count |
| `solace_message_spool_info_ingress_flows_allowed` | Ingress flows allowed |
| `solace_message_spool_info_mate_disk_partition_usage` | Mate disk partition usage |
| `solace_message_spool_info_max_disk_usage` | Max disk usage |
| `solace_message_spool_info_max_message_count` | Max message count |
| `solace_message_spool_info_max_message_spool_entities` | Max spool entities |
| `solace_message_spool_info_max_queue_topic_subscriptions` | Max queue/topic subscriptions |
| `solace_message_spool_info_max_transactions` | Max transactions |
| `solace_message_spool_info_message_count_utilization_percentage` | Message count utilization % |
| `solace_message_spool_info_message_spool_entities_used_by_dte` | Spool entities used by DTE |
| `solace_message_spool_info_message_spool_entities_used_by_queue` | Spool entities used by queues |
| `solace_message_spool_info_next_message_id` | Next message ID |
| `solace_message_spool_info_queue_topic_subscriptions_used` | Queue/topic subscriptions used |
| `solace_message_spool_info_spool_files_utilization_percentage` | Spool files utilization % |
| `solace_message_spool_info_total_messages_currently_spooled` | Total messages currently spooled |
| `solace_message_spool_info_transacted_session_count_utilization_percentage` | Transacted session count utilization % |
| `solace_message_spool_info_transacted_session_resource_utilization_percentage` | Transacted session resource utilization % |
| `solace_message_spool_info_transacted_sessions_local_used` | Local transacted sessions used |
| `solace_message_spool_info_transacted_sessions_used` | Total transacted sessions used |
| `solace_message_spool_info_transacted_sessions_xa_used` | XA transacted sessions used |
| `solace_message_spool_info_transaction_resource_utilization_percentage` | Transaction resource utilization % |
| `solace_message_spool_info_transactions_local_used` | Local transactions used |
| `solace_message_spool_info_transactions_used` | Total transactions used |
| `solace_message_spool_info_transactions_xa_used` | XA transactions used |
| `solace_message_spool_rates_message_vpn_spool_rates_qendpt_data_rates_current_egress_byte_rate_per_second` | VPN spool egress byte rate |
| `solace_message_spool_rates_message_vpn_spool_rates_qendpt_data_rates_current_egress_rate_per_second` | VPN spool egress msg rate |
| `solace_message_spool_rates_message_vpn_spool_rates_qendpt_data_rates_current_ingress_byte_rate_per_second` | VPN spool ingress byte rate |
| `solace_message_spool_rates_message_vpn_spool_rates_qendpt_data_rates_current_ingress_rate_per_second` | VPN spool ingress msg rate |
| `solace_message_spool_rates_total_message_vpn_spool_rates_qendpt_data_rates_current_egress_byte_rate_per_second` | Total VPN spool egress byte rate |
| `solace_message_spool_rates_total_message_vpn_spool_rates_qendpt_data_rates_current_egress_rate_per_second` | Total VPN spool egress msg rate |
| `solace_message_spool_rates_total_message_vpn_spool_rates_qendpt_data_rates_current_ingress_byte_rate_per_second` | Total VPN spool ingress byte rate |
| `solace_message_spool_rates_total_message_vpn_spool_rates_qendpt_data_rates_current_ingress_rate_per_second` | Total VPN spool ingress msg rate |
| `solace_message_spool_service_status` | Spool service status |
| `solace_message_spool_standby_status` | Spool standby status |
| `solace_message_spool_stats_destination_group_error` | Destination group errors |
| `solace_message_spool_stats_discard_duplicate` | Discards due to duplicate messages |
| `solace_message_spool_stats_discard_errored_message` | Discards due to errored messages |
| `solace_message_spool_stats_discard_max_msg_size_exceeded` | Discards — max message size exceeded |
| `solace_message_spool_stats_discard_max_msg_usage_exceeded` | Discards — max message usage exceeded |
| `solace_message_spool_stats_discard_nodest` | Discards — no destination |
| `solace_message_spool_stats_discard_ooo` | Discards — out of order |
| `solace_message_spool_stats_discard_other` | Discards — other reasons |
| `solace_message_spool_stats_discard_publisher_not_found` | Discards — publisher not found |
| `solace_message_spool_stats_discard_qendpt_over_quota` | Discards — queue/endpoint over quota |
| `solace_message_spool_stats_discard_queue_not_found` | Discards — queue not found |
| `solace_message_spool_stats_discard_remote_router_spooling_not_supported` | Discards — remote router spooling not supported |
| `solace_message_spool_stats_discard_spool_file_limit_exceeded` | Discards — spool file limit exceeded |
| `solace_message_spool_stats_discard_spool_over_quota` | Discards — spool over quota |
| `solace_message_spool_stats_discard_spool_to_adb_fail` | Discards — spool to ADB failure |
| `solace_message_spool_stats_discard_spool_to_disk_fail` | Discards — spool to disk failure |
| `solace_message_spool_stats_discard_spooling_not_ready` | Discards — spooling not ready |
| `solace_message_spool_stats_ingress_messages` | Total ingress messages spooled |
| `solace_message_spool_stats_ingress_messages_async_replicated` | Async replicated ingress messages |
| `solace_message_spool_stats_ingress_messages_demoted` | Demoted ingress messages |
| `solace_message_spool_stats_ingress_messages_from_replication_mate` | Messages received from replication mate |
| `solace_message_spool_stats_ingress_messages_promoted` | Promoted ingress messages |
| `solace_message_spool_stats_ingress_messages_sync_replicated` | Sync replicated ingress messages |
| `solace_message_spool_stats_low_priority_msg_congestion_discard` | Low priority message congestion discards |
| `solace_message_spool_stats_max_redelivery_exceeded_discard_messages` | Max redelivery exceeded discards |
| `solace_message_spool_stats_max_redelivery_exceeded_to_dmq_failures` | Max redelivery exceeded DMQ failures |
| `solace_message_spool_stats_max_redelivery_exceeded_to_dmq_messages` | Max redelivery exceeded DMQ messages |
| `solace_message_spool_stats_max_transaction_resources_exceeded` | Max transaction resources exceeded |
| `solace_message_spool_stats_max_transactions_exceeded` | Max transactions exceeded |
| `solace_message_spool_stats_no_local_delivery_discard` | No local delivery discards |
| `solace_message_spool_stats_open_session_max_sessions_exceeded` | Open session — max sessions exceeded |
| `solace_message_spool_stats_open_session_other_failures` | Open session — other failures |
| `solace_message_spool_stats_open_session_success` | Open session — successes |
| `solace_message_spool_stats_promoted_messages_replicated` | Promoted messages replicated |
| `solace_message_spool_stats_publish_acl_denied` | Publish ACL denied |
| `solace_message_spool_stats_replication_is_standby_discard` | Replication standby discards |
| `solace_message_spool_stats_smf_ttl_exceeded` | SMF TTL exceeded discards |
| `solace_message_spool_stats_spool_shutdown_discard` | Spool shutdown discards |
| `solace_message_spool_stats_sync_replication_ineligible_discard` | Sync replication ineligible discards |
| `solace_message_spool_stats_total_deleted_messages` | Total deleted messages |
| `solace_message_spool_stats_total_egress_selector_match_messages` | Egress selector match messages |
| `solace_message_spool_stats_total_egress_selector_mismatch_messages` | Egress selector mismatch messages |
| `solace_message_spool_stats_total_ingress_selector_match_messages` | Ingress selector match messages |
| `solace_message_spool_stats_total_ingress_selector_mismatch_messages` | Ingress selector mismatch messages |
| `solace_message_spool_stats_total_ttl_exceeded_discard_messages` | TTL exceeded discards |
| `solace_message_spool_stats_total_ttl_expired_discard_messages` | TTL expired discards |
| `solace_message_spool_stats_total_ttl_expired_to_dmq_failures` | TTL expired — DMQ delivery failures |
| `solace_message_spool_stats_total_ttl_expired_to_dmq_messages` | TTL expired — messages sent to DMQ |
| `solace_message_spool_stats_transactions_commit` | Transaction commits |
| `solace_message_spool_stats_transactions_fail` | Transaction failures |
| `solace_message_spool_stats_transactions_msgs_consumed` | Messages consumed in transactions |
| `solace_message_spool_stats_transactions_msgs_published` | Messages published in transactions |
| `solace_message_spool_stats_transactions_msgs_retrieved_from_adb_or_disk` | Messages retrieved from ADB/disk |
| `solace_message_spool_stats_transactions_msgs_spooled_to_adb` | Messages spooled to ADB |
| `solace_message_spool_stats_transactions_rollback` | Transaction rollbacks |
| `solace_message_spool_stats_transactions_success` | Transaction successes |
| `solace_message_spool_stats_user_profile_deny_guaranteed` | Guaranteed messaging denied by user profile |
| `solace_message_spool_status` | Spool overall status |

---

## Message VPN

| Metric | Description |
|--------|-------------|
| `solace_message_vpn_vpn_current_egress_flows` | Current egress flows |
| `solace_message_vpn_vpn_current_ingress_flows` | Current ingress flows |
| `solace_message_vpn_vpn_current_messages_spooled` | Current messages spooled |
| `solace_message_vpn_vpn_current_queues_and_topic_endpoints` | Current queues and topic endpoints |
| `solace_message_vpn_vpn_current_spool_usage_mb` | Current spool usage (MB) |
| `solace_message_vpn_vpn_current_transacted_sessions` | Current transacted sessions |
| `solace_message_vpn_vpn_current_transactions` | Current transactions |
| `solace_message_vpn_vpn_maximum_egress_flows` | Maximum egress flows |
| `solace_message_vpn_vpn_maximum_ingress_flows` | Maximum ingress flows |
| `solace_message_vpn_vpn_maximum_queues_and_topic_endpoints` | Maximum queues and topic endpoints |
| `solace_message_vpn_vpn_maximum_spool_usage_mb` | Maximum spool usage (MB) |
| `solace_message_vpn_vpn_maximum_transacted_sessions` | Maximum transacted sessions |
| `solace_message_vpn_vpn_maximum_transactions` | Maximum transactions |
| `solace_message_vpn_vpn_num_queues` | Number of queues |
| `solace_message_vpn_vpn_num_topic_endpoints` | Number of topic endpoints |
| `solace_message_vpn_vpn_queues_unbound_and_enabled_with_messages` | Queues unbound, enabled, and holding messages |
| `solace_message_vpn_vpn_transacted_sessions_local_used` | Local transacted sessions used |
| `solace_message_vpn_vpn_transacted_sessions_xa_used` | XA transacted sessions used |
| `solace_message_vpn_vpn_transactions_local_used` | Local transactions used |
| `solace_message_vpn_vpn_transactions_xa_used` | XA transactions used |

---

## Queues

> Labels available: `queue_name`, `vpn_name`, `durable`, `quota`, `bind_count`

| Metric | Description |
|--------|-------------|
| `solace_queues_queue_info_bind_count` | Number of consumers bound to the queue |
| `solace_queues_queue_info_current_spool_usage_in_mb` | Current spool usage per queue (MB) |
| `solace_queues_queue_info_num_messages_spooled` | Number of messages currently spooled |
| `solace_queues_queue_rates_qendpt_data_rates_current_egress_byte_rate_per_second` | Queue egress byte rate (bytes/s) |
| `solace_queues_queue_rates_qendpt_data_rates_current_egress_rate_per_second` | Queue egress message rate (msg/s) |
| `solace_queues_queue_rates_qendpt_data_rates_current_ingress_byte_rate_per_second` | Queue ingress byte rate (bytes/s) |
| `solace_queues_queue_rates_qendpt_data_rates_current_ingress_rate_per_second` | Queue ingress message rate (msg/s) |

---

## VPN Stats

| Metric | Description |
|--------|-------------|
| `solace_vpn_stats_average_egress_byte_rate_per_minute` | Average egress byte rate (bytes/min) |
| `solace_vpn_stats_average_egress_rate_per_minute` | Average egress message rate (msg/min) |
| `solace_vpn_stats_average_ingress_byte_rate_per_minute` | Average ingress byte rate (bytes/min) |
| `solace_vpn_stats_average_ingress_rate_per_minute` | Average ingress message rate (msg/min) |
| `solace_vpn_stats_client_control_bytes_received` | Control bytes received |
| `solace_vpn_stats_client_control_bytes_sent` | Control bytes sent |
| `solace_vpn_stats_client_control_messages_received` | Control messages received |
| `solace_vpn_stats_client_control_messages_sent` | Control messages sent |
| `solace_vpn_stats_client_data_bytes_received` | Data bytes received |
| `solace_vpn_stats_client_data_bytes_sent` | Data bytes sent |
| `solace_vpn_stats_client_data_messages_received` | Data messages received |
| `solace_vpn_stats_client_data_messages_sent` | Data messages sent |
| `solace_vpn_stats_client_direct_bytes_received` | Direct bytes received |
| `solace_vpn_stats_client_direct_bytes_sent` | Direct bytes sent |
| `solace_vpn_stats_client_direct_messages_received` | Direct messages received |
| `solace_vpn_stats_client_direct_messages_sent` | Direct messages sent |
| `solace_vpn_stats_client_non_persistent_bytes_received` | Non-persistent bytes received |
| `solace_vpn_stats_client_non_persistent_bytes_sent` | Non-persistent bytes sent |
| `solace_vpn_stats_client_non_persistent_messages_received` | Non-persistent messages received |
| `solace_vpn_stats_client_non_persistent_messages_sent` | Non-persistent messages sent |
| `solace_vpn_stats_client_persistent_bytes_received` | Persistent bytes received |
| `solace_vpn_stats_client_persistent_bytes_sent` | Persistent bytes sent |
| `solace_vpn_stats_client_persistent_messages_received` | Persistent messages received |
| `solace_vpn_stats_client_persistent_messages_sent` | Persistent messages sent |
| `solace_vpn_stats_current_egress_byte_rate_per_second` | Current egress byte rate (bytes/s) |
| `solace_vpn_stats_current_egress_rate_per_second` | Current egress message rate (msg/s) |
| `solace_vpn_stats_current_ingress_byte_rate_per_second` | Current ingress byte rate (bytes/s) |
| `solace_vpn_stats_current_ingress_rate_per_second` | Current ingress message rate (msg/s) |
| `solace_vpn_stats_egress_discards_client_not_connected` | Egress discards — client not connected |
| `solace_vpn_stats_egress_discards_compression_congestion` | Egress discards — compression congestion |
| `solace_vpn_stats_egress_discards_message_elided` | Egress discards — message elided |
| `solace_vpn_stats_egress_discards_msg_spool_egress_discards` | Egress discards — spool |
| `solace_vpn_stats_egress_discards_total_egress_discards` | Total egress discards |
| `solace_vpn_stats_egress_discards_transmit_congestion` | Egress discards — transmit congestion |
| `solace_vpn_stats_egress_discards_ttl_exceeded` | Egress discards — TTL exceeded |
| `solace_vpn_stats_ingress_discards_message_spool_congestion` | Ingress discards — spool congestion |
| `solace_vpn_stats_ingress_discards_msg_spool_discards` | Ingress discards — spool |
| `solace_vpn_stats_ingress_discards_msg_too_big` | Ingress discards — message too big |
| `solace_vpn_stats_ingress_discards_no_subscription_match` | Ingress discards — no subscription match |
| `solace_vpn_stats_ingress_discards_parse_error` | Ingress discards — parse error |
| `solace_vpn_stats_ingress_discards_publish_topic_acl` | Ingress discards — publish topic ACL |
| `solace_vpn_stats_ingress_discards_topic_parse_error` | Ingress discards — topic parse error |
| `solace_vpn_stats_ingress_discards_total_ingress_discards` | Total ingress discards |
| `solace_vpn_stats_ingress_discards_ttl_exceeded` | Ingress discards — TTL exceeded |
| `solace_vpn_stats_login_msgs_received` | Login messages received |
| `solace_vpn_stats_login_msgs_sent` | Login messages sent |
| `solace_vpn_stats_ssl_stats_average_egress_ssl_rate_per_minute` | Average egress SSL rate (msg/min) |
| `solace_vpn_stats_ssl_stats_average_ingress_ssl_rate_per_minute` | Average ingress SSL rate (msg/min) |
| `solace_vpn_stats_ssl_stats_current_egress_ssl_rate_per_second` | Current egress SSL rate (msg/s) |
| `solace_vpn_stats_ssl_stats_current_ingress_ssl_rate_per_second` | Current ingress SSL rate (msg/s) |
| `solace_vpn_stats_ssl_stats_egress_ssl_bytes` | Total egress SSL bytes |
| `solace_vpn_stats_ssl_stats_ingress_ssl_bytes` | Total ingress SSL bytes |
| `solace_vpn_stats_total_client_bytes_received` | Total client bytes received |
| `solace_vpn_stats_total_client_bytes_sent` | Total client bytes sent |
| `solace_vpn_stats_total_client_messages_received` | Total client messages received |
| `solace_vpn_stats_total_client_messages_sent` | Total client messages sent |
| `solace_vpn_stats_zip_stats_current_egress_compressed_rate_per_second` | Compressed egress rate (bytes/s) |
| `solace_vpn_stats_zip_stats_current_egress_uncompressed_rate_per_second` | Uncompressed egress rate (bytes/s) |
| `solace_vpn_stats_zip_stats_current_ingress_compressed_rate_per_second` | Compressed ingress rate (bytes/s) |
| `solace_vpn_stats_zip_stats_current_ingress_uncompressed_rate_per_second` | Uncompressed ingress rate (bytes/s) |

---

## VPN Connections & Limits

| Metric | Description |
|--------|-------------|
| `solace_vpn_connections` | Current VPN connections |
| `solace_vpn_connections_service_amqp` | Current AMQP connections |
| `solace_vpn_connections_service_mqtt` | Current MQTT connections |
| `solace_vpn_connections_service_rest_incoming` | Current REST incoming connections |
| `solace_vpn_connections_service_rest_outgoing` | Current REST outgoing connections |
| `solace_vpn_connections_service_smf` | Current SMF connections |
| `solace_vpn_connections_service_web` | Current WebSocket connections |
| `solace_vpn_export_subscriptions_percent_complete` | Export subscriptions % complete |
| `solace_vpn_max_connections` | Max allowed VPN connections |
| `solace_vpn_max_connections_service_amqp` | Max AMQP connections |
| `solace_vpn_max_connections_service_mqtt` | Max MQTT connections |
| `solace_vpn_max_connections_service_rest_incoming` | Max REST incoming connections |
| `solace_vpn_max_connections_service_rest_outgoing` | Max REST outgoing connections |
| `solace_vpn_max_connections_service_smf` | Max SMF connections |
| `solace_vpn_max_connections_service_web` | Max WebSocket connections |
| `solace_vpn_max_subscriptions` | Max subscriptions |
| `solace_vpn_replication_state` | VPN replication state |
| `solace_vpn_replication_status` | VPN replication status |
| `solace_vpn_replication_sync_eligible` | VPN replication sync eligible |
| `solace_vpn_total_local_unique_subscriptions` | Total local unique subscriptions |
| `solace_vpn_total_remote_unique_subscriptions` | Total remote unique subscriptions |
| `solace_vpn_total_unique_subscriptions` | Total unique subscriptions |

---

## Kafka

| Metric | Description |
|--------|-------------|
| `solace_kafka_broker_connection_count` | Kafka broker connections |
| `solace_kafka_kafka_senders_kafka_sender_enabled` | Kafka sender enabled (0/1) |
| `solace_kafka_kafka_senders_kafka_sender_rx_message_byte_count` | Kafka sender bytes received |
| `solace_kafka_kafka_senders_kafka_sender_rx_message_count` | Kafka sender messages received |
| `solace_kafka_kafka_senders_kafka_sender_rx_request_byte_count` | Kafka sender request bytes received |
| `solace_kafka_kafka_senders_kafka_sender_rx_request_count` | Kafka sender requests received |
| `solace_kafka_kafka_senders_kafka_sender_tx_message_byte_count` | Kafka sender bytes transmitted |
| `solace_kafka_kafka_senders_kafka_sender_tx_message_count` | Kafka sender messages transmitted |
| `solace_kafka_kafka_senders_kafka_sender_tx_request_byte_count` | Kafka sender request bytes transmitted |
| `solace_kafka_kafka_senders_kafka_sender_tx_request_count` | Kafka sender requests transmitted |
| `solace_kafka_kafka_senders_kafka_sender_up` | Kafka sender up (0/1) |
| `solace_kafka_receiver_count` | Total Kafka receivers |
| `solace_kafka_receiver_operational_count` | Operational Kafka receivers |
| `solace_kafka_sender_count` | Total Kafka senders |
| `solace_kafka_sender_operational_count` | Operational Kafka senders |

---

## Redundancy

| Metric | Description |
|--------|-------------|
| `solace_redundancy_is_service_active` | Service is active (0/1) |
| `solace_redundancy_links_status` | Redundancy link status |
| `solace_redundancy_oper_status_adb_link_up` | ADB link up (0/1) |
| `solace_redundancy_redundancy_status` | Redundancy overall status |
| `solace_redundancy_up_or_disabled` | Redundancy up or disabled (0/1) |
| `solace_redundancy_virtual_routers_backup_status_activity` | Backup virtual router activity |
| `solace_redundancy_virtual_routers_primary_status_activity` | Primary virtual router activity |

---

## System / Infrastructure

| Metric | Description |
|--------|-------------|
| `solace_clusters_cluster_topology_issue_count` | Cluster topology issue count |
| `solace_config_sync_status_oper_status` | Config sync operational status |
| `solace_config_sync_up_or_disabled` | Config sync up or disabled (0/1) |
| `solace_container_memory_limit` | Container memory limit (bytes) |
| `solace_container_memory_rss` | Container RSS memory (bytes) |
| `solace_container_memory_usage` | Container memory usage (bytes) |
| `solace_distributed_tracing_product_key_enabled` | Distributed tracing enabled (0/1) |
| `solace_dmr_cluster_status` | DMR cluster status |
| `solace_dmr_link_status` | DMR link status |
| `solace_interface_status` | Network interface status |
| `solace_max_guaranteed_message_size` | Max guaranteed message size |
| `solace_max_kafka_bridge_count` | Max Kafka bridge count |
| `solace_max_kafka_broker_connection_count` | Max Kafka broker connection count |
| `solace_ntp_in_sync` | NTP in sync (0/1) |
| `solace_ntp_intake_offset` | NTP intake offset |
| `solace_ntp_offset` | NTP offset |
| `solace_physical_memory_usage_percent` | Physical memory usage % |
| `solace_queue_unbound_and_enabled_with_messages` | Queue unbound, enabled, with messages |
| `solace_services_max_connections_service_rest_outgoing` | Max REST outgoing connections |
| `solace_sli_availability_guaranteed_active_health_check_success` | Health check successes |
| `solace_sli_availability_guaranteed_active_health_check_total` | Health check total attempts |
| `solace_slot_infos_slot_info_nab_buffer_load_factor` | NAB buffer load factor |
| `solace_ssl_active_tcp_connections` | Active SSL/TLS TCP connections |
| `solace_ssl_server_certificate_days_to_expire_count` | SSL certificate days to expiry |
| `solace_storage_element_used_percentage` | Storage element used % |
| `solace_subscription_memory_usage_percent` | Subscription memory usage % |
| `solace_subscriptions_total_unique_subscriptions` | Total unique subscriptions |
| `solace_system_post_status` | System POST status |
| `solace_users_user` | User count |

---

## OTel Collector Self-Metrics

| Metric | Description |
|--------|-------------|
| `solace_otelcol_can_connect` | OTel Collector can connect (0/1) |
| `solace_otelcol_exporter_queue_capacity` | Exporter queue capacity |
| `solace_otelcol_exporter_queue_size` | Exporter queue current size |
| `solace_otelcol_exporter_send_failed_log_records` | Failed log record exports |
| `solace_otelcol_exporter_send_failed_metric_points` | Failed metric point exports |
| `solace_otelcol_exporter_sent_log_records` | Successfully exported log records |
| `solace_otelcol_exporter_sent_metric_points` | Successfully exported metric points |
| `solace_otelcol_process_cpu_seconds` | Collector CPU time (seconds) |
| `solace_otelcol_process_memory_rss` | Collector RSS memory (bytes) |
| `solace_otelcol_process_runtime_heap_alloc_bytes` | Go heap allocated bytes |
| `solace_otelcol_process_runtime_total_alloc_bytes` | Go total allocated bytes |
| `solace_otelcol_process_runtime_total_sys_memory_bytes` | Go total system memory |
| `solace_otelcol_process_uptime` | Collector uptime (seconds) |
| `solace_otelcol_processor_filter_datapoints_filtered` | Data points filtered out |
| `solace_otelcol_receiver_accepted_log_records` | Accepted log records |
| `solace_otelcol_receiver_accepted_metric_points` | Accepted metric points |
| `solace_otelcol_receiver_failed_log_records` | Failed log record ingestion |
| `solace_otelcol_receiver_failed_metric_points` | Failed metric point ingestion |
| `solace_otelcol_receiver_refused_log_records` | Refused log records |
| `solace_otelcol_receiver_refused_metric_points` | Refused metric points |
