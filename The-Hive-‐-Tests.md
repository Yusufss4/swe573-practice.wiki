## Test Categories

### 1. Authentication & Authorization Tests (`test_auth.py`, `test_rbac.py`)
- User registration (validation, duplicate checks)
- Login/logout
- Password hashing
- JWT token handling
- Profile updates
- Role-based access control (User/Moderator/Admin)
- Permission checks

### 2. Core Feature Tests

**Offers & Needs** (`test_offers.py`, `test_needs.py`)
- CRUD operations
- Location validation
- Capacity management
- Status transitions
- Expiration handling

**Handshake/Proposals** (`test_handshake.py`)
- Proposing help for offers/needs
- Accepting/rejecting proposals
- Capacity limits
- Status workflows

**Participants** (`test_participants.py`)
- Applying to offers/needs
- Accepting participants
- Capacity enforcement
- Role management

### 3. Business Logic Tests

**TimeBank Ledger** (`test_ledger.py`)
- Double-entry bookkeeping
- Balance updates
- Reciprocity limit (10-hour debt limit)
- Transaction audit trail
- Exchange completion
- Balance integrity verification

**Ratings** (`test_ratings.py`)
- Creating ratings (multi-category)
- Blind rating system (visibility control)
- Rating visibility deadlines
- Rating retrieval and display

### 4. Integration & Workflow Tests

**Golden Path** (`test_golden_path_need.py`)
- End-to-end workflows
- Complete exchange scenarios
- Reciprocity limit in real scenarios

### 5. Feature-Specific Tests

**Forum** (`test_forum.py`)
- Discussion topics
- Event topics
- Comments
- Tag associations
- Search and filtering

**Search** (`test_search.py`)
- Text search
- Tag filtering
- Type filtering (offers/needs)
- Pagination
- Tag autocomplete

**Map** (`test_map.py`)
- Location approximation (privacy)
- Distance calculations
- Sorting by distance
- Tag filtering on map
- Remote vs in-person items

**Notifications** (`test_notifications.py`)
- Notification creation
- Marking as read
- Pagination
- Different notification types
- WebSocket integration

**Moderation** (`test_moderation.py`)
- Reporting system
- Moderator actions (suspend, ban, remove content)
- Report filtering and stats
- Permission checks

**Time Slots** (`test_time_slots.py`)
- Creating offers/needs with time slots
- Time slot validation
- Date/time format validation

**Social Media** (`test_social_media.py`)
- Social media profile links
- Validation

### 6. Infrastructure Tests

**Health Checks** (`test_health.py`)
- API health endpoint
- Root endpoint

**User Timezone** (`test_user_timezone.py`)
- Timezone handling

## Test Characteristics

- Framework: pytest with FastAPI TestClient
- Database: In-memory SQLite for isolation
- Type: Unit and integration tests
- Coverage: 217 tests across 19 test files
- Focus: API endpoints, business logic, data validation, security

These tests cover core functionality, business rules, security, and edge cases.

Test Output:

```bash
=================================================================================== test session starts ====================================================================================
platform linux -- Python 3.11.14, pytest-9.0.1, pluggy-1.6.0 -- /usr/local/bin/python3.11
cachedir: .pytest_cache
rootdir: /app
configfile: pyproject.toml
plugins: anyio-4.12.0, asyncio-1.3.0, cov-7.0.0
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
collected 217 items

tests/test_auth.py::test_register_user PASSED                                                                                                                                        [  0%]
tests/test_auth.py::test_register_duplicate_username PASSED                                                                                                                          [  0%]
tests/test_auth.py::test_register_duplicate_email PASSED                                                                                                                             [  1%]
tests/test_auth.py::test_register_invalid_email PASSED                                                                                                                               [  1%]
tests/test_auth.py::test_register_short_username PASSED                                                                                                                              [  2%]
tests/test_auth.py::test_register_short_password PASSED                                                                                                                              [  2%]
tests/test_auth.py::test_login_success PASSED                                                                                                                                        [  3%]
tests/test_auth.py::test_login_wrong_password PASSED                                                                                                                                 [  3%]
tests/test_auth.py::test_login_nonexistent_user PASSED                                                                                                                               [  4%]
tests/test_auth.py::test_login_inactive_user PASSED                                                                                                                                  [  4%]
tests/test_auth.py::test_get_current_user_with_token PASSED                                                                                                                          [  5%]
tests/test_auth.py::test_get_current_user_without_token PASSED                                                                                                                       [  5%]
tests/test_auth.py::test_get_current_user_invalid_token PASSED                                                                                                                       [  5%]
tests/test_auth.py::test_logout PASSED                                                                                                                                               [  6%]
tests/test_auth.py::test_password_hashing PASSED                                                                                                                                     [  6%]
tests/test_auth.py::test_user_roles PASSED                                                                                                                                           [  7%]
tests/test_auth.py::test_update_profile PASSED                                                                                                                                       [  7%]
tests/test_auth.py::test_update_profile_tags_limit PASSED                                                                                                                            [  8%]
tests/test_auth.py::test_update_profile_invalid_preset_avatar PASSED                                                                                                                 [  8%]
tests/test_auth.py::test_get_preset_avatars PASSED                                                                                                                                   [  9%]
tests/test_auth.py::test_profile_includes_tags PASSED                                                                                                                                [  9%]
tests/test_forum.py::test_create_discussion_topic PASSED                                                                                                                             [ 10%]
tests/test_forum.py::test_create_event_topic PASSED                                                                                                                                  [ 10%]
tests/test_forum.py::test_create_topic_invalid_type PASSED                                                                                                                           [ 11%]
tests/test_forum.py::test_link_offer_to_event PASSED                                                                                                                                 [ 11%]
tests/test_forum.py::test_link_need_to_event PASSED                                                                                                                                  [ 11%]
tests/test_forum.py::test_cannot_link_both_offer_and_need PASSED                                                                                                                     [ 12%]
tests/test_forum.py::test_bidirectional_links PASSED                                                                                                                                 [ 12%]
tests/test_forum.py::test_list_topics PASSED                                                                                                                                         [ 13%]
tests/test_forum.py::test_filter_by_topic_type PASSED                                                                                                                                [ 13%]
tests/test_forum.py::test_search_by_keyword PASSED                                                                                                                                   [ 14%]
tests/test_forum.py::test_filter_by_tags PASSED                                                                                                                                      [ 14%]
tests/test_forum.py::test_events_ordered_by_recency PASSED                                                                                                                           [ 15%]
tests/test_forum.py::test_get_topic PASSED                                                                                                                                           [ 15%]
tests/test_forum.py::test_update_topic PASSED                                                                                                                                        [ 16%]
tests/test_forum.py::test_only_creator_can_update PASSED                                                                                                                             [ 16%]
tests/test_forum.py::test_delete_topic PASSED                                                                                                                                        [ 17%]
tests/test_forum.py::test_create_comment PASSED                                                                                                                                      [ 17%]
tests/test_forum.py::test_list_comments PASSED                                                                                                                                       [ 17%]
tests/test_forum.py::test_update_comment PASSED                                                                                                                                      [ 18%]
tests/test_forum.py::test_delete_comment PASSED                                                                                                                                      [ 18%]
tests/test_forum.py::test_comment_count_increments PASSED                                                                                                                            [ 19%]
tests/test_forum.py::test_pagination PASSED                                                                                                                                          [ 19%]
tests/test_golden_path_need.py::test_golden_path_complete_need_workflow PASSED                                                                                                       [ 20%]
tests/test_golden_path_need.py::test_golden_path_with_reciprocity_limit_check PASSED                                                                                                 [ 20%]
tests/test_handshake.py::test_propose_help_for_offer PASSED                                                                                                                          [ 21%]
tests/test_handshake.py::test_propose_help_for_need PASSED                                                                                                                           [ 21%]
tests/test_handshake.py::test_propose_without_message PASSED                                                                                                                         [ 22%]
tests/test_handshake.py::test_accept_handshake_by_requester PASSED                                                                                                                   [ 22%]
tests/test_handshake.py::test_only_requester_can_accept PASSED                                                                                                                       [ 23%]
tests/test_handshake.py::test_cannot_accept_if_full PASSED                                                                                                                           [ 23%]
tests/test_handshake.py::test_cannot_propose_if_already_full PASSED                                                                                                                  [ 23%]
tests/test_handshake.py::test_proposer_sees_pending_until_accepted PASSED                                                                                                            [ 24%]
tests/test_handshake.py::test_requester_sees_pending_proposals PASSED                                                                                                                [ 24%]
tests/test_handshake.py::test_handshake_increments_accepted_count PASSED                                                                                                             [ 25%]
tests/test_handshake.py::test_need_handshake_workflow PASSED                                                                                                                         [ 25%]
tests/test_health.py::test_health_check PASSED                                                                                                                                       [ 26%]
tests/test_health.py::test_root_endpoint PASSED                                                                                                                                      [ 26%]
tests/test_ledger.py::test_complete_exchange_offer_double_entry_bookkeeping PASSED                                                                                                   [ 27%]
tests/test_ledger.py::test_complete_exchange_need_double_entry_bookkeeping PASSED                                                                                                    [ 27%]
tests/test_ledger.py::test_complete_exchange_balance_updates PASSED                                                                                                                  [ 28%]
tests/test_ledger.py::test_complete_exchange_creates_transfer_record PASSED                                                                                                          [ 28%]
tests/test_ledger.py::test_complete_exchange_marks_participant_completed PASSED                                                                                                      [ 29%]
tests/test_ledger.py::test_complete_exchange_partial_confirmation PASSED                                                                                                             [ 29%]
tests/test_ledger.py::test_complete_exchange_ledger_audit_trail PASSED                                                                                                               [ 29%]
tests/test_ledger.py::test_complete_exchange_only_accepted_status PASSED                                                                                                             [ 30%]
tests/test_ledger.py::test_check_reciprocity_limit_allows_positive_balance PASSED                                                                                                    [ 30%]
tests/test_ledger.py::test_check_reciprocity_limit_allows_within_limit PASSED                                                                                                        [ 31%]
tests/test_ledger.py::test_check_reciprocity_limit_warns_at_80_percent PASSED                                                                                                        [ 31%]
tests/test_ledger.py::test_check_reciprocity_limit_blocks_at_limit PASSED                                                                                                            [ 32%]
tests/test_ledger.py::test_check_reciprocity_limit_blocks_exactly_at_limit PASSED                                                                                                    [ 32%]
tests/test_ledger.py::test_verify_balance_integrity_valid PASSED                                                                                                                     [ 33%]
tests/test_ledger.py::test_verify_balance_integrity_detects_mismatch PASSED                                                                                                          [ 33%]
tests/test_ledger.py::test_complete_exchange_prevents_concurrent_completion PASSED                                                                                                   [ 34%]
tests/test_ledger.py::test_complete_exchange_multiple_exchanges_cumulative_balance PASSED                                                                                            [ 34%]
tests/test_ledger.py::test_ledger_history_endpoint_integration PASSED                                                                                                                [ 35%]
tests/test_ledger.py::test_ledger_pagination PASSED                                                                                                                                  [ 35%]
tests/test_map.py::test_approximate_coordinate_rounds_to_two_decimals PASSED                                                                                                         [ 35%]
tests/test_map.py::test_map_feed_returns_approximate_coords_not_exact PASSED                                                                                                         [ 36%]
tests/test_map.py::test_map_feed_never_exposes_exact_location PASSED                                                                                                                 [ 36%]
tests/test_map.py::test_haversine_distance_calculation PASSED                                                                                                                        [ 37%]
tests/test_map.py::test_map_feed_calculates_distance_when_user_location_provided PASSED                                                                                              [ 37%]
tests/test_map.py::test_map_feed_sorts_by_distance PASSED                                                                                                                            [ 38%]
tests/test_map.py::test_map_feed_remote_items_have_no_distance PASSED                                                                                                                [ 38%]
tests/test_map.py::test_map_feed_remote_items_sorted_last PASSED                                                                                                                     [ 39%]
tests/test_map.py::test_map_feed_returns_only_active_items PASSED                                                                                                                    [ 39%]
tests/test_map.py::test_map_feed_filters_by_tags PASSED                                                                                                                              [ 40%]
tests/test_map.py::test_map_feed_filters_by_multiple_tags PASSED                                                                                                                     [ 40%]
tests/test_map.py::test_map_feed_includes_both_offers_and_needs PASSED                                                                                                               [ 41%]
tests/test_map.py::test_map_feed_pagination PASSED                                                                                                                                   [ 41%]
tests/test_map.py::test_map_feed_response_includes_user_location PASSED                                                                                                              [ 41%]
tests/test_map.py::test_map_feed_works_without_user_location PASSED                                                                                                                  [ 42%]
tests/test_moderation.py::test_user_can_report_user PASSED                                                                                                                           [ 42%]
tests/test_moderation.py::test_user_can_report_offer PASSED                                                                                                                          [ 43%]
tests/test_moderation.py::test_user_can_report_need PASSED                                                                                                                           [ 43%]
tests/test_moderation.py::test_user_can_report_comment PASSED                                                                                                                        [ 44%]
tests/test_moderation.py::test_cannot_report_without_item PASSED                                                                                                                     [ 44%]
tests/test_moderation.py::test_cannot_self_report PASSED                                                                                                                             [ 45%]
tests/test_moderation.py::test_moderator_can_list_reports PASSED                                                                                                                     [ 45%]
tests/test_moderation.py::test_moderator_can_filter_reports PASSED                                                                                                                   [ 46%]
tests/test_moderation.py::test_moderator_can_get_report_stats PASSED                                                                                                                 [ 46%]
tests/test_moderation.py::test_moderator_can_resolve_report PASSED                                                                                                                   [ 47%]
tests/test_moderation.py::test_moderator_can_remove_offer PASSED                                                                                                                     [ 47%]
tests/test_moderation.py::test_moderator_can_remove_need PASSED                                                                                                                      [ 47%]
tests/test_moderation.py::test_moderator_can_remove_comment PASSED                                                                                                                   [ 48%]
tests/test_moderation.py::test_moderator_can_suspend_user PASSED                                                                                                                     [ 48%]
tests/test_moderation.py::test_moderator_can_ban_user PASSED                                                                                                                         [ 49%]
tests/test_moderation.py::test_cannot_suspend_moderator PASSED                                                                                                                       [ 49%]
tests/test_moderation.py::test_cannot_self_suspend PASSED                                                                                                                            [ 50%]
tests/test_moderation.py::test_moderator_can_unsuspend_user PASSED                                                                                                                   [ 50%]
tests/test_moderation.py::test_regular_user_cannot_access_moderation PASSED                                                                                                          [ 51%]
tests/test_needs.py::test_create_need_remote PASSED                                                                                                                                  [ 51%]
tests/test_needs.py::test_create_need_with_location PASSED                                                                                                                           [ 52%]
tests/test_needs.py::test_list_needs PASSED                                                                                                                                          [ 52%]
tests/test_needs.py::test_extend_need PASSED                                                                                                                                         [ 52%]
tests/test_needs.py::test_update_need PASSED                                                                                                                                         [ 53%]
tests/test_needs.py::test_delete_need PASSED                                                                                                                                         [ 53%]
tests/test_notifications.py::test_list_notifications_empty PASSED                                                                                                                    [ 54%]
tests/test_notifications.py::test_create_notification_helper PASSED                                                                                                                  [ 54%]
tests/test_notifications.py::test_list_notifications_with_data PASSED                                                                                                                [ 55%]
tests/test_notifications.py::test_mark_notification_as_read PASSED                                                                                                                   [ 55%]
tests/test_notifications.py::test_mark_notification_as_read_already_read PASSED                                                                                                      [ 56%]
tests/test_notifications.py::test_mark_notification_as_read_not_found PASSED                                                                                                         [ 56%]
tests/test_notifications.py::test_mark_notification_as_read_wrong_user PASSED                                                                                                        [ 57%]
tests/test_notifications.py::test_mark_all_as_read PASSED                                                                                                                            [ 57%]
tests/test_notifications.py::test_notification_pagination PASSED                                                                                                                     [ 58%]
tests/test_notifications.py::test_notification_filter_unread_only PASSED                                                                                                             [ 58%]
tests/test_notifications.py::test_notify_application_received PASSED                                                                                                                 [ 58%]
tests/test_notifications.py::test_notify_application_accepted PASSED                                                                                                                 [ 59%]
tests/test_notifications.py::test_notify_exchange_completed PASSED                                                                                                                   [ 59%]
tests/test_notifications.py::test_notify_exchange_awaiting_confirmation PASSED                                                                                                       [ 60%]
tests/test_notifications.py::test_notify_rating_received PASSED                                                                                                                      [ 60%]
tests/test_notifications.py::test_notification_related_entities PASSED                                                                                                               [ 61%]
tests/test_notifications.py::test_notification_types PASSED                                                                                                                          [ 61%]
tests/test_notifications.py::test_notification_unauthorized PASSED                                                                                                                   [ 62%]
tests/test_notifications.py::test_notification_ordering PASSED                                                                                                                       [ 62%]
tests/test_offers.py::test_create_offer_remote PASSED                                                                                                                                [ 63%]
tests/test_offers.py::test_create_offer_with_location PASSED                                                                                                                         [ 63%]
tests/test_offers.py::test_create_offer_missing_location PASSED                                                                                                                      [ 64%]
tests/test_offers.py::test_list_offers PASSED                                                                                                                                        [ 64%]
tests/test_offers.py::test_list_my_offers PASSED                                                                                                                                     [ 64%]
tests/test_offers.py::test_get_offer PASSED                                                                                                                                          [ 65%]
tests/test_offers.py::test_update_offer PASSED                                                                                                                                       [ 65%]
tests/test_offers.py::test_cannot_decrease_capacity_below_accepted PASSED                                                                                                            [ 66%]
tests/test_offers.py::test_extend_offer PASSED                                                                                                                                       [ 66%]
tests/test_offers.py::test_renew_expired_offer PASSED                                                                                                                                [ 67%]
tests/test_offers.py::test_delete_offer PASSED                                                                                                                                       [ 67%]
tests/test_offers.py::test_cannot_update_others_offer PASSED                                                                                                                         [ 68%]
tests/test_offers.py::test_pagination PASSED                                                                                                                                         [ 68%]
tests/test_participants.py::test_offer_help_for_offer PASSED                                                                                                                         [ 69%]
tests/test_participants.py::test_offer_help_for_need PASSED                                                                                                                          [ 69%]
tests/test_participants.py::test_cannot_offer_help_to_own_offer PASSED                                                                                                               [ 70%]
tests/test_participants.py::test_accept_participant_for_offer PASSED                                                                                                                 [ 70%]
tests/test_participants.py::test_offer_marked_full_when_capacity_reached PASSED                                                                                                      [ 70%]
tests/test_participants.py::test_cannot_exceed_capacity PASSED                                                                                                                       [ 71%]
tests/test_participants.py::test_concurrent_accepts_dont_exceed_capacity SKIPPED (SQLite in-memory doesn't support proper concurrent transactions. Test passes with PostgreSQL.)     [ 71%]
tests/test_participants.py::test_only_creator_can_accept_participants PASSED                                                                                                         [ 72%]
tests/test_participants.py::test_list_offer_participants PASSED                                                                                                                      [ 72%]
tests/test_participants.py::test_need_acceptance_flow PASSED                                                                                                                         [ 73%]
tests/test_ratings.py::TestCreateRating::test_create_rating_with_all_categories PASSED                                                                                               [ 73%]
tests/test_ratings.py::TestCreateRating::test_create_rating_with_all_categories_and_comment PASSED                                                                                   [ 74%]
tests/test_ratings.py::TestCreateRating::test_create_rating_missing_required_category PASSED                                                                                         [ 74%]
tests/test_ratings.py::TestCreateRating::test_create_rating_invalid_category_rating PASSED                                                                                           [ 75%]
tests/test_ratings.py::TestCreateRating::test_cannot_rate_invalid_recipient PASSED                                                                                                   [ 75%]
tests/test_ratings.py::TestCreateRating::test_cannot_rate_incomplete_exchange PASSED                                                                                                 [ 76%]
tests/test_ratings.py::TestCreateRating::test_cannot_rate_twice PASSED                                                                                                               [ 76%]
tests/test_ratings.py::TestBlindRatings::test_rating_status_before_submission PASSED                                                                                                 [ 76%]
tests/test_ratings.py::TestBlindRatings::test_rating_status_after_one_submission PASSED                                                                                              [ 77%]
tests/test_ratings.py::TestBlindRatings::test_rating_visible_after_both_submit PASSED                                                                                                [ 77%]
tests/test_ratings.py::TestGetRatings::test_get_user_ratings_visible_only PASSED                                                                                                     [ 78%]
tests/test_ratings.py::TestGetRatings::test_get_exchange_ratings PASSED                                                                                                              [ 78%]
tests/test_ratings.py::TestGetRatings::test_hidden_ratings_not_returned PASSED                                                                                                       [ 79%]
tests/test_ratings.py::TestRatingLabels::test_get_rating_labels PASSED                                                                                                               [ 79%]
tests/test_ratings.py::TestRatingAuthorization::test_unauthenticated_cannot_create_rating PASSED                                                                                     [ 80%]
tests/test_ratings.py::TestRatingAuthorization::test_non_participant_cannot_rate PASSED                                                                                              [ 80%]
tests/test_rbac.py::test_regular_user_access PASSED                                                                                                                                  [ 81%]
tests/test_rbac.py::test_regular_user_forbidden_moderator PASSED                                                                                                                     [ 81%]
tests/test_rbac.py::test_regular_user_forbidden_admin PASSED                                                                                                                         [ 82%]
tests/test_rbac.py::test_moderator_access_user_endpoint PASSED                                                                                                                       [ 82%]
tests/test_rbac.py::test_moderator_access_moderator_endpoint PASSED                                                                                                                  [ 82%]
tests/test_rbac.py::test_moderator_forbidden_admin PASSED                                                                                                                            [ 83%]
tests/test_rbac.py::test_admin_access_all_endpoints PASSED                                                                                                                           [ 83%]
tests/test_rbac.py::test_custom_role_dependency PASSED                                                                                                                               [ 84%]
tests/test_rbac.py::test_no_token_returns_401 PASSED                                                                                                                                 [ 84%]
tests/test_rbac.py::test_invalid_token_returns_401 PASSED                                                                                                                            [ 85%]
tests/test_rbac.py::test_inactive_user_denied PASSED                                                                                                                                 [ 85%]
tests/test_search.py::test_search_empty_database PASSED                                                                                                                              [ 86%]
tests/test_search.py::test_search_text_query PASSED                                                                                                                                  [ 86%]
tests/test_search.py::test_search_by_type_offer PASSED                                                                                                                               [ 87%]
tests/test_search.py::test_search_by_type_need PASSED                                                                                                                                [ 87%]
tests/test_search.py::test_search_by_tags_any PASSED                                                                                                                                 [ 88%]
tests/test_search.py::test_search_by_tags_all PASSED                                                                                                                                 [ 88%]
tests/test_search.py::test_search_by_remote_flag PASSED                                                                                                                              [ 88%]
tests/test_search.py::test_search_sort_by_recency PASSED                                                                                                                             [ 89%]
tests/test_search.py::test_search_pagination PASSED                                                                                                                                  [ 89%]
tests/test_search.py::test_search_combined_filters PASSED                                                                                                                            [ 90%]
tests/test_search.py::test_list_tags PASSED                                                                                                                                          [ 90%]
tests/test_search.py::test_tag_autocomplete PASSED                                                                                                                                   [ 91%]
tests/test_search.py::test_tags_created_on_demand PASSED                                                                                                                             [ 91%]
tests/test_social_media.py::TestSocialMediaUpdate::test_update_social_media_all_fields PASSED                                                                                        [ 92%]
tests/test_social_media.py::TestSocialMediaUpdate::test_update_social_media_partial PASSED                                                                                           [ 92%]
tests/test_social_media.py::TestSocialMediaUpdate::test_update_social_media_clear_existing PASSED                                                                                    [ 93%]
tests/test_social_media.py::TestSocialMediaUpdate::test_update_social_media_with_other_fields PASSED                                                                                 [ 93%]
tests/test_social_media.py::TestSocialMediaGet::test_get_own_profile_with_social_media PASSED                                                                                        [ 94%]
tests/test_social_media.py::TestSocialMediaGet::test_get_own_profile_without_social_media PASSED                                                                                     [ 94%]
tests/test_social_media.py::TestSocialMediaGet::test_get_other_user_profile_with_social_media PASSED                                                                                 [ 94%]
tests/test_social_media.py::TestSocialMediaGet::test_get_other_user_profile_without_social_media PASSED                                                                              [ 95%]
tests/test_social_media.py::TestSocialMediaGet::test_get_profile_public_no_auth PASSED                                                                                               [ 95%]
tests/test_social_media.py::TestSocialMediaValidation::test_social_blog_accepts_url PASSED                                                                                           [ 96%]
tests/test_social_media.py::TestSocialMediaValidation::test_social_username_accepts_simple_string PASSED                                                                             [ 96%]
tests/test_time_slots.py::test_create_offer_with_time_slots PASSED                                                                                                                   [ 97%]
tests/test_time_slots.py::test_create_offer_without_time_slots PASSED                                                                                                                [ 97%]
tests/test_time_slots.py::test_update_offer_time_slots PASSED                                                                                                                        [ 98%]
tests/test_time_slots.py::test_create_need_with_time_slots PASSED                                                                                                                    [ 98%]
tests/test_time_slots.py::test_invalid_time_range PASSED                                                                                                                             [ 99%]
tests/test_time_slots.py::test_invalid_time_format PASSED                                                                                                                            [ 99%]
tests/test_time_slots.py::test_invalid_date_format PASSED                                                                                                                            [100%]

===================================================================================== warnings summary =====================================================================================
../usr/local/lib/python3.11/site-packages/starlette/routing.py:712
  /usr/local/lib/python3.11/site-packages/starlette/routing.py:712: PytestCollectionWarning: cannot collect 'test_router' because it is not a function.
    async def __call__(self, scope: Scope, receive: Receive, send: Send) -> None:

tests/test_notifications.py::test_notify_application_received
  /app/tests/test_notifications.py:386: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notify_application_accepted
  /app/tests/test_notifications.py:422: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notify_exchange_completed
  /app/tests/test_notifications.py:469: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    alice_notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notify_exchange_completed
  /app/tests/test_notifications.py:475: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    bob_notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notify_exchange_awaiting_confirmation
  /app/tests/test_notifications.py:513: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notify_rating_received
  /app/tests/test_notifications.py:537: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    notifications = session.query(Notification).filter(

tests/test_notifications.py::test_notification_types
  /app/tests/test_notifications.py:594: DeprecationWarning:
          🚨 You probably want to use `session.exec()` instead of `session.query()`.

          `session.exec()` is SQLModel's own short version with increased type
          annotations.

          Or otherwise you might want to use `session.execute()` instead of
          `session.query()`.

    notifications = session.query(Notification).filter(

-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
================================================================== 216 passed, 1 skipped, 8 warnings in 70.39s (0:01:10) ===================================================================
```