# SkiesEconomy Integration Wiki

A comprehensive guide for developers integrating with the SkiesEconomy plugin in their own Bukkit/Spigot plugins.

## Table of Contents

1. [Getting Started](#getting-started)
2. [Direct API Integration](#direct-api-integration)
3. [Vault Integration](#vault-integration)
4. [API Reference](#api-reference)
5. [Code Examples](#code-examples)
6. [Best Practices](#best-practices)
7. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Prerequisites

- Bukkit/Spigot 1.16+ server
- SkiesEconomy plugin installed and enabled
- Maven or Gradle for dependency management

### Adding SkiesEconomy as a Dependency

In your `pom.xml`:

```xml
<dependency>
    <groupId>com.itzacat</groupId>
    <artifactId>skieseconomy</artifactId>
    <version>1.0</version>
    <scope>provided</scope>
</dependency>
```

### Plugin Dependencies

Add SkiesEconomy as a dependency in your `plugin.yml`:

```yaml
name: MyPlugin
version: 1.0
main: com.example.MyPlugin
depend: [SkiesEconomy]  # Hard dependency
# or
softdepend: [SkiesEconomy]  # Soft dependency (recommended)
```

---

## Direct API Integration

The most direct way to interact with the SkiesEconomy plugin is through the **EconomyManager** API.

### Getting the EconomyManager

```java
import com.itzacat.Plugin;
import com.itzacat.economy.EconomyManager;
import org.bukkit.Bukkit;
import org.bukkit.plugin.Plugin;

public class MyPluginIntegration {
    
    private EconomyManager economyManager;
    
    public MyPluginIntegration() {
        Plugin skiesEconomy = Bukkit.getPluginManager().getPlugin("SkiesEconomy");
        
        if (skiesEconomy != null && skiesEconomy instanceof Plugin) {
            this.economyManager = ((Plugin) skiesEconomy).getEconomyManager();
        } else {
            // Handle case where SkiesEconomy is not available
            getLogger().warning("SkiesEconomy not found!");
        }
    }
}
```

### Checking if SkiesEconomy is Enabled

```java
public boolean isSkiesEconomyAvailable() {
    Plugin plugin = Bukkit.getPluginManager().getPlugin("SkiesEconomy");
    return plugin != null && plugin.isEnabled();
}
```

---

## Vault Integration

If your plugin uses Vault for economy operations, SkiesEconomy supports Vault integration out of the box.

### Adding Vault Dependency

```xml
<dependency>
    <groupId>net.milkbowl</groupId>
    <artifactId>VaultAPI</artifactId>
    <version>1.7</version>
    <scope>provided</scope>
</dependency>
```

### Using Vault

```java
import net.milkbowl.vault.economy.Economy;
import org.bukkit.Bukkit;
import org.bukkit.entity.Player;
import org.bukkit.plugin.RegisteredServiceProvider;

public class VaultIntegration {
    
    private static Economy econ = null;
    
    public static boolean setupEconomy() {
        if (Bukkit.getServer().getPluginManager().getPlugin("Vault") == null) {
            return false;
        }
        
        RegisteredServiceProvider<Economy> rsp = Bukkit.getServer()
            .getServicesManager().getRegistration(Economy.class);
        
        if (rsp == null) {
            return false;
        }
        
        econ = rsp.getProvider();
        return econ != null;
    }
    
    public static double getBalance(Player player) {
        if (econ == null) return -1;
        return econ.getBalance(player);
    }
    
    public static boolean withdraw(Player player, double amount) {
        if (econ == null) return false;
        return econ.withdrawPlayer(player, amount).transactionSucceeded();
    }
    
    public static boolean deposit(Player player, double amount) {
        if (econ == null) return false;
        return econ.depositPlayer(player, amount).transactionSucceeded();
    }
}
```

### Enabling Vault Integration

Ensure your SkiesEconomy `config.yml` has:

```yaml
economy:
  use-vault: true
```

---

## API Reference

### EconomyManager Methods

#### Get Balance

```java
public double getBalance(OfflinePlayer player)
```

Returns the current balance of a player. If the player doesn't have an account, returns the starting balance.

**Parameters:**
- `player`: The player to check the balance for

**Returns:** The player's current balance as a double

**Example:**
```java
double balance = economyManager.getBalance(player);
player.sendMessage("Your balance: $" + balance);
```

---

#### Check if Account Exists

```java
public boolean hasAccount(OfflinePlayer player)
```

Checks if a player has an economy account.

**Parameters:**
- `player`: The player to check

**Returns:** `true` if the player has an account, `false` otherwise

**Example:**
```java
if (!economyManager.hasAccount(player)) {
    economyManager.createAccount(player);
}
```

---

#### Create Account

```java
public boolean createAccount(OfflinePlayer player)
```

Creates a new economy account for a player with the starting balance.

**Parameters:**
- `player`: The player to create an account for

**Returns:** `true` if account was created successfully, `false` if already exists

**Example:**
```java
if (economyManager.createAccount(player)) {
    player.sendMessage("Account created!");
} else {
    player.sendMessage("Account already exists!");
}
```

---

#### Check if Player Has Enough Money

```java
public boolean has(OfflinePlayer player, double amount)
```

Checks if a player has at least the specified amount of money.

**Parameters:**
- `player`: The player to check
- `amount`: The amount to check for

**Returns:** `true` if the player has at least that much money, `false` otherwise

**Example:**
```java
if (economyManager.has(player, 100.00)) {
    // Player can afford it
} else {
    player.sendMessage("You need $100.00 to do this!");
}
```

---

#### Deposit Money

```java
public boolean deposit(OfflinePlayer player, double amount)
```

Adds money to a player's account.

**Parameters:**
- `player`: The player to deposit money for
- `amount`: The amount to deposit (must be positive)

**Returns:** `true` if successful, `false` otherwise

**Example:**
```java
if (economyManager.deposit(player, 50.00)) {
    player.sendMessage("You received $50.00!");
} else {
    player.sendMessage("Failed to deposit money!");
}
```

---

#### Withdraw Money

```java
public boolean withdraw(OfflinePlayer player, double amount)
```

Removes money from a player's account.

**Parameters:**
- `player`: The player to withdraw from
- `amount`: The amount to withdraw (must be positive)

**Returns:** `true` if successful, `false` if insufficient funds or error

**Example:**
```java
if (economyManager.has(player, 25.00)) {
    if (economyManager.withdraw(player, 25.00)) {
        player.sendMessage("Payment of $25.00 processed!");
    }
} else {
    player.sendMessage("Insufficient funds!");
}
```

---

#### Set Balance

```java
public boolean setBalance(OfflinePlayer player, double amount)
```

Sets a player's balance to a specific amount.

**Parameters:**
- `player`: The player to set balance for
- `amount`: The new balance (must be non-negative)

**Returns:** `true` if successful, `false` otherwise

**Example:**
```java
economyManager.setBalance(player, 1000.00);
player.sendMessage("Your balance has been set to $1000.00!");
```

---

#### Format Currency

```java
public String format(double amount)
```

Formats a number as currency (e.g., 100.50 becomes "$100.50").

**Parameters:**
- `amount`: The amount to format

**Returns:** A formatted currency string

**Example:**
```java
String formatted = economyManager.format(150.75);
// formatted = "$150.75"
```

---

## Code Examples

### Example 1: Shop/Store Plugin

```java
import com.itzacat.Plugin;
import com.itzacat.economy.EconomyManager;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import org.bukkit.event.player.PlayerInteractEvent;
import org.bukkit.plugin.java.JavaPlugin;

public class ShopPlugin extends JavaPlugin implements Listener {
    
    private EconomyManager economyManager;
    private final double ITEM_PRICE = 10.00;
    
    @Override
    public void onEnable() {
        // Get SkiesEconomy
        Plugin skiesEconomy = getServer().getPluginManager().getPlugin("SkiesEconomy");
        if (skiesEconomy instanceof Plugin) {
            economyManager = ((Plugin) skiesEconomy).getEconomyManager();
        }
        
        getServer().getPluginManager().registerEvents(this, this);
    }
    
    @EventHandler
    public void onShopInteract(PlayerInteractEvent event) {
        Player player = event.getPlayer();
        
        // Check if player has enough money
        if (!economyManager.has(player, ITEM_PRICE)) {
            player.sendMessage("§cYou need " + economyManager.format(ITEM_PRICE) + 
                             " to buy this!");
            return;
        }
        
        // Process the purchase
        if (economyManager.withdraw(player, ITEM_PRICE)) {
            player.getInventory().addItem(new ItemStack(Material.DIAMOND));
            player.sendMessage("§aYou bought a diamond for " + 
                             economyManager.format(ITEM_PRICE) + "!");
        }
    }
}
```

### Example 2: Rewards/Prize System

```java
public class RewardSystem {
    
    private EconomyManager economyManager;
    
    public void giveReward(Player player, double amount, String reason) {
        // Check if account exists, create if needed
        if (!economyManager.hasAccount(player)) {
            economyManager.createAccount(player);
        }
        
        // Give the reward
        if (economyManager.deposit(player, amount)) {
            player.sendMessage("§6You received " + economyManager.format(amount) + 
                             " for " + reason + "!");
            
            // Broadcast to admins
            Bukkit.getLogger().info("Reward: " + player.getName() + " received " + 
                                   economyManager.format(amount));
        }
    }
}
```

### Example 3: Banking/Loan System

```java
public class BankingSystem {
    
    private EconomyManager economyManager;
    private final double LOAN_AMOUNT = 100.00;
    private final double INTEREST_RATE = 1.10; // 10% interest
    
    public void giveLoan(Player player) {
        // Ensure account exists
        if (!economyManager.hasAccount(player)) {
            economyManager.createAccount(player);
        }
        
        double loanAmount = LOAN_AMOUNT;
        economyManager.deposit(player, loanAmount);
        
        player.sendMessage("§aLoan approved! You received " + 
                         economyManager.format(loanAmount));
        player.sendMessage("§eRepay amount: " + 
                         economyManager.format(loanAmount * INTEREST_RATE));
    }
    
    public boolean repayLoan(Player player, double originalAmount) {
        double repayAmount = originalAmount * INTEREST_RATE;
        
        if (!economyManager.has(player, repayAmount)) {
            player.sendMessage("§cInsufficient funds! Need: " + 
                             economyManager.format(repayAmount));
            return false;
        }
        
        if (economyManager.withdraw(player, repayAmount)) {
            player.sendMessage("§aLoan repaid successfully!");
            return true;
        }
        
        return false;
    }
}
```

### Example 4: Job/Salary System

```java
public class JobSystem {
    
    private EconomyManager economyManager;
    private final Map<UUID, JobType> playerJobs = new HashMap<>();
    
    public void payPlayer(Player player) {
        JobType job = playerJobs.get(player.getUniqueId());
        if (job == null) return;
        
        double salary = job.getSalary();
        
        if (economyManager.deposit(player, salary)) {
            player.sendMessage("§aYou received your salary: " + 
                             economyManager.format(salary));
        }
    }
    
    public void checkBalance(Player player) {
        double balance = economyManager.getBalance(player);
        JobType job = playerJobs.get(player.getUniqueId());
        
        player.sendMessage("§6=== Account Info ===");
        player.sendMessage("Balance: " + economyManager.format(balance));
        if (job != null) {
            player.sendMessage("Job: " + job.getName());
            player.sendMessage("Salary: " + economyManager.format(job.getSalary()));
        }
    }
}

enum JobType {
    MINER("Miner", 50.00),
    FARMER("Farmer", 40.00),
    BUILDER("Builder", 60.00);
    
    private final String name;
    private final double salary;
    
    JobType(String name, double salary) {
        this.name = name;
        this.salary = salary;
    }
    
    public String getName() { return name; }
    public double getSalary() { return salary; }
}
```

### Example 5: Tax System

```java
public class TaxSystem {
    
    private EconomyManager economyManager;
    private final double TAX_RATE = 0.05; // 5% tax
    private double taxCollected = 0;
    
    public void processTransaction(Player player, double amount) {
        double tax = amount * TAX_RATE;
        double afterTax = amount - tax;
        
        if (economyManager.withdraw(player, amount)) {
            economyManager.deposit(player, afterTax);
            taxCollected += tax;
            
            player.sendMessage("§eTransaction: " + economyManager.format(amount));
            player.sendMessage("§6Tax (5%): " + economyManager.format(tax));
            player.sendMessage("§aYou received: " + economyManager.format(afterTax));
        }
    }
    
    public void payTaxes(OfflinePlayer collector) {
        if (taxCollected > 0) {
            economyManager.deposit(collector, taxCollected);
            taxCollected = 0;
        }
    }
}
```

---

## Best Practices

### 1. Always Check if SkiesEconomy is Available

```java
Plugin skiesEcon = Bukkit.getPluginManager().getPlugin("SkiesEconomy");
if (skiesEcon == null || !skiesEcon.isEnabled()) {
    getLogger().warning("SkiesEconomy not found or disabled!");
    getServer().getPluginManager().disablePlugin(this);
    return;
}
```

### 2. Cache the EconomyManager Reference

```java
// Store as a field to avoid repeated lookups
private EconomyManager economyManager;

@Override
public void onEnable() {
    Plugin skiesEcon = getServer().getPluginManager().getPlugin("SkiesEconomy");
    if (skiesEcon instanceof Plugin) {
        this.economyManager = ((Plugin) skiesEcon).getEconomyManager();
    }
}
```

### 3. Validate Amounts Before Operations

```java
public boolean safeWithdraw(Player player, double amount) {
    // Validate amount
    if (amount <= 0) {
        player.sendMessage("§cAmount must be positive!");
        return false;
    }
    
    if (!economyManager.has(player, amount)) {
        player.sendMessage("§cInsufficient funds!");
        return false;
    }
    
    return economyManager.withdraw(player, amount);
}
```

### 4. Create Accounts for New Players

```java
@EventHandler
public void onPlayerJoin(PlayerJoinEvent event) {
    Player player = event.getPlayer();
    
    if (!economyManager.hasAccount(player)) {
        economyManager.createAccount(player);
        player.sendMessage("§aWelcome! An economy account has been created for you.");
    }
}
```

### 5. Use Vault for Cross-Plugin Compatibility

Vault allows your plugin to work with any economy plugin, not just SkiesEconomy:

```java
if (Bukkit.getPluginManager().getPlugin("Vault") != null) {
    // Use Vault integration
    setupVault();
} else {
    // Fall back to direct SkiesEconomy API
    setupSkiesEconomy();
}
```

### 6. Format Currency Consistently

```java
// Always use economyManager.format() for consistent formatting
String message = "Cost: " + economyManager.format(amount);
```

### 7. Handle Offline Players

```java
// SkiesEconomy supports offline players
OfflinePlayer offline = Bukkit.getOfflinePlayer(UUID.fromString(uuid));
economyManager.deposit(offline, 100.00);
```

### 8. Log Economic Transactions

```java
public void logTransaction(OfflinePlayer player, double amount, String type) {
    String message = String.format("[ECONOMY] %s: %s - %s", 
        type, player.getName(), economyManager.format(amount));
    Bukkit.getLogger().info(message);
}
```

---

## Troubleshooting

### SkiesEconomy Plugin Not Found

**Problem:** Getting `NullPointerException` when trying to access `EconomyManager`.

**Solution:**
```java
Plugin skiesEcon = Bukkit.getPluginManager().getPlugin("SkiesEconomy");
if (skiesEcon == null) {
    getLogger().severe("SkiesEconomy plugin not found!");
    return;
}
if (!skiesEcon.isEnabled()) {
    getLogger().severe("SkiesEconomy plugin is disabled!");
    return;
}
```

### Vault Integration Not Working

**Problem:** `RegisteredServiceProvider` returns `null`.

**Solution:**
1. Ensure SkiesEconomy is installed and enabled
2. Check `config.yml` has `use-vault: true`
3. Ensure Vault plugin is installed
4. Restart the server after installing plugins

### Insufficient Funds Not Being Checked

**Problem:** Players can complete transactions they shouldn't afford.

**Solution:**
```java
// WRONG - doesn't verify sufficient funds
economyManager.withdraw(player, amount);

// RIGHT - verify first
if (economyManager.has(player, amount)) {
    if (economyManager.withdraw(player, amount)) {
        // Success!
    }
}
```

### Data Persistence Issues

**Problem:** Economy data is being lost after server restart.

**Solution:** SkiesEconomy automatically saves data. Ensure:
1. Server shutdown cleanly
2. No exceptions in the logs
3. `balances.yml` exists in the SkiesEconomy data folder

---

## Additional Resources


- **Vault Docs:** https://github.com/MilkBowl/Vault/wiki
- **Economy Standard:** https://github.com/MilkBowl/Vault/wiki/Economy-API

---

## Support

For integration issues or questions:
1. Check this wiki first
2. Review the code examples
3. Check server logs for errors
4. Ensure all dependencies are installed and enabled

---

**Last Updated:** January 28, 2026  
**Version:** 1.0
