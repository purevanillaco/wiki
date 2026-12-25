---
title: Claiming
---

# 🏕️ Claiming – Cool Gamemode

Claiming land protects your builds from griefing. A **land** is a group of claimed **chunks** (16×16 block columns, from bedrock to the build limit). You can see chunk borders in-game by pressing **F3 + G**.

You can claim in the **Overworld**, the **Nether** and **the End**.

---

## 🧭 Commands

| Command | Description |
| --- | --- |
| 🏕️ `/lands` | Opens the main menu. Almost everything below can also be done from here. |
| ➕ `/lands create <name>` | Creates a new land where you are standing. |
| 🚩 `/lands claim` | Claims the chunk you are standing in for the land you are editing. |
| 🔁 `/lands claim auto` | Claims every chunk you walk into. Stops on its own after **2 minutes**. |
| ➖ `/lands unclaim` | Unclaims the chunk you are standing in. |
| 🗺️ `/lands map` | Shows a map of nearby lands. You can click a chunk on the map to claim it. |
| ✏️ `/lands edit <land>` | Picks which of your lands `/lands claim` adds chunks to. |
| 🏷️ `/lands rename <name>` | Renames your land. |
| 📍 `/lands setspawn` | Sets your land's spawn point. |
| 🚀 `/lands spawn <land>` | Teleports to a land's spawn. |
| 🤝 `/lands trust <player>` | Trusts a player in your land. |
| 🗑️ `/lands delete <land>` | Deletes a land. |

{{% hint info %}}
You don't need to run `/lands create` first: if you `/lands claim` without a land, one is created for you with your name. You can rename it later.
{{% /hint %}}

---

## 💰 Claiming costs

Claims are paid in [gems (▲)](../economy) from your **personal balance**. Land banks are disabled.

### 🎁 What's free

- **Creating a land** costs nothing. It also claims the **3×3 area of chunks** around you for free.
- Every player has **4 free chunk claims**. These are shared between all the lands you own or are trusted in.

### 📈 What you pay for

After your free chunks, each new chunk costs gems:

| | |
| --- | --- |
| Starting price | **50 ▲** per chunk |
| Price increase | **+3%** for every chunk the land claims |
| Maximum price | **15,000 ▲** per chunk |

The bigger a land gets, the more each new chunk costs. Plan your base before you claim, and only claim the chunks you really need.

{{% hint danger %}}
**Unclaiming gives no refund.** If you unclaim a chunk, the gems you paid for it are gone. This also applies to chunks claimed with a claim block.
{{% /hint %}}

### 🧾 Other costs

| Action | Cost |
| --- | --- |
| Creating a land | Free |
| Renaming a land | Free (once per day) |
| Setting or moving your land spawn | Free |
| Teleporting to a land spawn | Free |
| Transferring ownership to another player | **5,000 ▲** |
| Keeping your land (upkeep) | None. There are no upkeep or taxes. |

---

## 🔢 Limits

How many lands you can own, and how big each one can be, depends on your [rank](http://purevanilla.co/shop/cool):

| Rank | Lands you can own | Max chunks per land |
| --- | --- | --- |
| Default | 4 | 25 |
| Hero | 4 | 36 |
| Elite | 5 | 49 |
| Platinum | 5 | 64 |
| Immortal | 6 | 81 |
| Divine | 6 | 100 |
| Titan | 7 | 121 |
| Leaf | 9 | 121 |
| Allay | 11 | 144 |

For everyone:

- You can trust **as many players** as you want in your lands.
- You can be trusted in **as many lands** as you want.

---

## 📐 Claiming rules

### Lands must be in one piece

Each land must be a single connected area. If you claim a chunk that doesn't touch your land, it is created as a **new land** instead, and uses one of your land slots.

### Keep your distance

You can't claim right next to someone else's land. There must be a **1-chunk gap** between different lands. The other land's owner can let you claim up to their border by giving your role permission to do so.

### Land names

- 5 to 24 characters
- Letters only: no spaces, numbers or colors

---

## 🧱 Claim blocks

A **claim block** claims the chunks around the spot where you place it. Claim blocks:

- Can only be used by the player who received them.
- **Don't count** toward your chunk limit.
- Are **not refunded** if you unclaim the chunk.

---

## 🚫 Not available on Cool

The Cool gamemode uses a simple claiming setup. These features are turned off:

- Sub-areas inside lands
- Renting or selling land
- Nations, wars and relations (allies and enemies)
- Land banks, upkeep and taxes
- Camps (temporary lands)

---

## 🔗 Related

- [Warps](../warps): turn your land into a public warp and charge for access.
- [Economy](../economy): how to earn the gems you need to claim.
