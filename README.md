# Qlo
# LotteryETH - Decentralized Lottery DApp

A modern, fully functional Ethereum lottery DApp featuring two lottery games with Chainlink VRF integration for provably fair and verifiable randomness.

## 🎮 Games

### Super ETH
- **Match:** 5 out of 50 numbers + 2 Super Numbers out of 12
- **Cost:** 0.01 ETH per line
- **Jackpot:** Starting at (What is in the current pool) If the pool is less than 1000, the prize of 1000 is in an additional pool. If it is more than 1000, remove the additional pool.
- **Draws:** Tuesday & Friday at 21:00 UTC

### LOTTO ETH
- **Match:** 6 out of 50 numbers + 1 Super Number out of 12
- **Cost:** 0.001 ETH per line
- **Jackpot:** Starting at (What is in the current pool) If the pool is less than 100, the prize of 100 is in an additional pool. If it is more than 100, remove the additional pool.
- **Draws:** Saturday & Wednesday at 21:00 UTC



## 🛠️ Tech Stack

### Smart Contracts
- **Solidity 0.8.20**
- **Chainlink VRF V2** - Verifiable randomness
- **OpenZeppelin** - Security audited contracts
- **Hardhat** - Development framework

### Frontend
- **React 18** - UI framework
- **TypeScript** - Type safety
- **Tailwind CSS** - Styling
- **Vite** - Build tool
- **Ethers.js v6** - Web3 interaction
- **Zustand** - State management
- **React Hot Toast** - Notifications
- **Lucide React** - Icons

## 🚀 Getting Started

## 🎯 Features

### Smart Contracts
✅ Chainlink VRF V2 Integration
✅ Secure random number generation
✅ Multiple prize tiers
✅ Automated draw scheduling
✅ Prize distribution logic
✅ Reentrancy protection
✅ Owner controls

### Frontend
✅ Modern, responsive UI
✅ MetaMask wallet integration
✅ Real-time balance display
✅ Number selector with Quick Pick
✅ Ticket management
✅ Prize odds display
✅ Live notifications
✅ Dark mode support
✅ Mobile-optimized
### Backend
a hybrid approach combining a traditional backend with Web3 indexing is most effective:
Core Framework: Node.js with Express:

## 📊 Odds & Prize Distribution

### Super ETH Prize Tiers
| Tier | Match | Odds |
|------|-------|------|
| 1 | 5+2 | 1 in 139,838,160 |
| 2 | 5+1 | 1 in 6,991,908 |
| 3 | 5+0 | 1 in 3,107,515 |
| 4 | 4+2 | 1 in 621,503 |
| 5 | 4+1 | 1 in 31,075 |
| 6 | 3+2 | 1 in 14,125 |
| 7 | 4+0 | 1 in 13,811 |
| 8 | 2+2 | 1 in 985 |
| 9 | 3+1 | 1 in 706 |
| 10 | 3+0 | 1 in 314 |
| 11 | 1+2 | 1 in 188 |
| 12 | 2+1 | 1 in 49 |

### LOTTO ETH Prize Tiers
| Tier | Match | Odds |
|------|-------|------|
| 1 | 6+Super | 1 in 139,838,160 |
| 2 | 6 | 1 in 15,537,573 |
| 3 | 5+Super | 1 in 542,008 |
| 4 | 5 | 1 in 60,223 |
| 5 | 4+Super | 1 in 10,324 |
| 6 | 4 | 1 in 1,147 |
| 7 | 3+Super | 1 in 567 |
| 8 | 3 | 1 in 63 |
| 9 | 2+Super | 1 in 76 |

## 🔐 Security

- ✅ Chainlink VRF for cryptographically secure randomness
- ✅ ReentrancyGuard protection on all external functions
- ✅ Owner-based access control
- ✅ Comprehensive input validation
- ✅ Safe transfer patterns
- ✅ Audit-ready code quality

## 🌐 Deployment

### Supported Networks
- Ethereum Mainnet
- Sepolia Testnet
- Arbitrum
- Polygon

## 🎨 UI/UX Features

- **Modern Design:** Clean, gradient-based interface
- **Responsive:** Mobile, tablet, and desktop optimized
- **Dark Mode:** Full dark theme support
- **Animations:** Smooth transitions and interactions
- **Accessibility:** WCAG compliant
- **Performance:** Optimized bundle, lazy loading

## 🔄 How It Works

1. **Purchase Ticket**
   - Connect Web3 wallet
   - Select lucky numbers
   - Confirm transaction
   - Get ticket ID

2. **Draw Process**
   - Request random numbers from Chainlink VRF
   - Receive cryptographically secure numbers
   - Draw is finalized on-chain

3. **Check Results**
   - Input ticket number
   - See matched numbers
   - Determine prize tier

4. **Claim Prize**
   - Confirm prize eligibility
   - Receive instant payout to wallet

## 📄 License

MIT License - See LICENSE file for details


## 📞 Support

For issues, questions, or suggestions:
- Open a GitHub issue
- Join our Discord
- Email: support@lotteryeth.io

## ⚠️ Disclaimer

This project is for educational purposes. Lottery games involve risk. Please verify all contracts and audit before mainnet deployment.

---

**Happy Playing! 🍀**

Built with ❤️ using Ethereum & Chainlink VRF

# Qlo
