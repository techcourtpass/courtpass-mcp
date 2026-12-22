# CourtPass MCP server

Find tennis, padel and pickleball clubs, check live court times and get a booking link from any MCP client. Signed-in players see their own bookings and passes; club staff, coaches and advertisers manage their work from chat.

| | |
| --- | --- |
| Endpoint | `https://mcp.courtpass.com/mcp` (Streamable HTTP) |
| MCP Registry name | `com.courtpass/courtpass` |
| Website | https://mcp.courtpass.com |
| Support | support@courtpass.com |

This repository holds documentation only. CourtPass hosts and runs the server; there is nothing to install.

## Connect

### VS Code and GitHub Copilot

Add this to `.vscode/mcp.json` in your workspace (or to your user MCP configuration):

```json
{
  "servers": {
    "courtpass": {
      "type": "http",
      "url": "https://mcp.courtpass.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http courtpass https://mcp.courtpass.com/mcp
```

### Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "courtpass": {
      "url": "https://mcp.courtpass.com/mcp"
    }
  }
}
```

### Claude and ChatGPT

Add `https://mcp.courtpass.com/mcp` as a custom connector (Claude: Settings → Connectors → Add custom connector; ChatGPT: developer mode → add a connector).

## Sign-in

Tools that only show public information work without an account. The first time you use a tool that needs your CourtPass account, your client opens the CourtPass sign-in page (OAuth 2.1 with PKCE). After that, every tool runs as you, with the same permissions you have on the CourtPass website and apps.

| Address | Sign-in |
| --- | --- |
| `https://mcp.courtpass.com/mcp` | Only when a tool needs your account |
| `https://mcp.courtpass.com/mcp/player`, `/club`, `/pro`, `/advertiser` | Up front; shows only that role's tools |
| `https://mcp.courtpass.com/mcp/public` | Never; public tools only |

## Tools

### No account needed

| Tool | What it does |
| --- | --- |
| `search_clubs` | Search clubs by city or country and by sport, with starting prices and ratings |
| `find_club_or_city` | Find a club or a city by name |
| `get_club` | Club details: courts, amenities, opening hours, passes, memberships, lessons and programs |
| `check_court_availability` | Free court start times for a date |
| `check_ball_machine_availability` | Free ball machine rental times |
| `list_club_sessions` | Clinic and open play sessions |
| `create_booking_link` | A courtpass.com checkout link for a court time, with player names |
| `create_product_link` | A courtpass.com link to book a clinic, open play, ball machine, lesson, guest pass or membership |

### Players (signed in)

`whoami`, `list_my_bookings`, `get_my_booking`, `list_my_passes`, `get_my_wallet`, `cancel_my_booking_request` (shows a refund preview first and cancels only after confirmation).

### Club owners and staff

`club_list_my_clubs`, `club_get_today`, `club_get_calendar_day`, `club_list_bookings`, `club_get_booking`, `club_approve_booking_request`, `club_decline_booking_request`, `club_cancel_booking`, `club_check_in`, `club_list_change_requests`, `club_decide_change_request`, `club_block_courts`, `club_remove_court_block`. Each is limited to the permissions of the user's role at that club.

### Coaches

`pro_get_home`, `pro_list_schedule`, `pro_get_lesson`, `pro_list_students`, `pro_get_availability`, `pro_set_availability`.

### Advertisers

`ads_list_campaigns`, `ads_get_campaign_stats`, `ads_get_wallet`, `ads_list_products`.

## Example prompts

- "Find tennis clubs in Fort Myers I can book."
- "Which courts are free at Unlimited Tennis Club tomorrow after 6pm? Send me the booking link."
- "When can I rent the ball machine there on Saturday morning?"
- "What bookings do I have this week?"
- "Anything waiting for approval at my club today?"
- "Block court 2 for maintenance next Monday 7–9am."

## Payments and safety

- No payment happens in the chat. Booking tools return a link, and the player confirms and pays on courtpass.com.
- Every tool has a title and read-only or destructive annotations, so your client can ask before it runs one that changes something.
- Cancelling a booking or a booking request, declining a request and removing a court block all show a preview first and go ahead only after you confirm.
- Tools only return data the signed-in account is allowed to see.

## Privacy and support

- Privacy policy: https://courtpass.com/legal/privacy
- Terms of service: https://courtpass.com/legal/terms
- Support: support@courtpass.com
