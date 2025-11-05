# Commercial Fishing Auction Platform

A blockchain-based seafood marketplace built on Stacks that enables real-time auctions of daily catch from fishing boats to buyers, with integrated quality verification and logistics coordination.

## Overview

The Commercial Fishing Auction Platform revolutionizes the seafood supply chain by connecting fishing vessels directly with buyers through a transparent, efficient blockchain-based auction system. The platform ensures quality standards, fair pricing through competitive bidding, and streamlined logistics from boat to buyer.

## Key Features

### Catch Auction Management
- **Listing Creation**: Fishing boats register daily catches with species, quantity, and quality certifications
- **Real-time Bidding**: Buyers place competitive bids with automatic winner determination
- **Multiple Auction Types**: Support for English auctions (ascending price) and Dutch auctions (descending price)
- **Time-bound Auctions**: Automated auction closure at specified block heights

### Quality Verification
- **Multi-level Grading**: Premium, Grade A, Grade B, and Standard quality classifications
- **Certification Tracking**: Record quality certifications and inspector information
- **Compliance Standards**: Meet food safety and quality regulations
- **Verification History**: Immutable record of all quality assessments

### Buyer-Seller Matching
- **Automated Winner Selection**: Highest bid wins at auction close
- **Fair Price Discovery**: Transparent competitive bidding process
- **Buyer Reputation**: Track successful purchases and payment history
- **Seller Performance**: Monitor catch quality and delivery reliability

### Payment Processing
- **Escrow Management**: Secure fund holding during auction and delivery
- **Automatic Release**: Payment released upon delivery confirmation
- **Dispute Handling**: Refund mechanisms for quality issues
- **Transaction Records**: Complete audit trail of all payments

### Logistics Coordination
- **Delivery Scheduling**: Set pickup times and delivery locations
- **Status Tracking**: Monitor shipment from boat to destination
- **Cold Chain Verification**: Ensure temperature requirements are maintained
- **Delivery Confirmation**: Buyer verification of receipt and quality

## Smart Contract Architecture

### Core Contract: `auction-manager`

The platform is built on a comprehensive smart contract that orchestrates all auction activities:

#### Data Structures
- **Catch Listings**: Details of available catches including species, quantity, quality, and seller information
- **Auctions**: Auction parameters, current bids, status, and timing
- **Bids**: Bid history with amounts, bidders, and timestamps
- **Quality Certifications**: Verification records and inspector details
- **Sales**: Complete transaction records from auction to delivery

#### Key Functions
- `register-catch`: Fishing boats list their catch with specifications
- `certify-quality`: Quality inspectors verify and grade catch
- `start-auction`: Initiate auction with reserve price and duration
- `place-bid`: Buyers submit bids on active auctions
- `close-auction`: Finalize auction and determine winner
- `process-payment`: Handle escrow and payment flows
- `schedule-delivery`: Coordinate pickup and delivery logistics
- `confirm-delivery`: Verify receipt and release payment
- `handle-dispute`: Process quality complaints and refunds

## Use Cases

### For Fishing Vessels
- List catches immediately upon return to port
- Set reserve prices to ensure profitability
- Access multiple buyers simultaneously
- Receive guaranteed payment through escrow
- Build reputation for quality and reliability

### For Seafood Buyers
- Access fresh catch in real-time
- Participate in competitive auctions
- Verify quality before purchase
- Streamline procurement logistics
- Maintain transparent transaction records

### For Quality Inspectors
- Certify catch quality using standardized criteria
- Maintain professional credentials on-chain
- Build reputation for accurate assessments
- Support food safety compliance

### For Supply Chain Managers
- Track catch from boat to market
- Monitor cold chain compliance
- Coordinate delivery logistics
- Access complete audit trail

## Technical Stack

- **Blockchain**: Stacks (Bitcoin-anchored layer)
- **Smart Contract Language**: Clarity
- **Development Framework**: Clarinet
- **Payment Token**: STX (native Stacks token)

## Security Features

- **Immutable Records**: All transactions permanently recorded on blockchain
- **Escrow Protection**: Funds secured until delivery confirmation
- **Quality Verification**: Independent inspection before sale finalization
- **Dispute Resolution**: Built-in mechanisms for handling issues
- **Access Control**: Role-based permissions for different participants

## Auction Types

### English Auction (Ascending Price)
- Starts at reserve price
- Buyers submit increasing bids
- Highest bidder wins at close
- Common for premium catches

### Dutch Auction (Descending Price)
- Starts above market price
- Price decreases over time
- First bidder to accept wins
- Useful for quick sales

## Quality Standards

### Premium Grade
- Highest quality catch
- Superior freshness and handling
- Premium pricing
- Strict certification requirements

### Grade A
- Excellent quality
- Good freshness
- Competitive pricing
- Standard certification

### Grade B
- Good quality
- Acceptable condition
- Value pricing
- Basic certification

### Standard
- Acceptable quality
- Economical pricing
- Minimal certification

## Getting Started

### Prerequisites
- [Clarinet](https://github.com/hirosystems/clarinet) installed
- Basic understanding of Clarity smart contracts
- STX tokens for transactions
- Node.js and npm (for testing)

### Installation

```bash
# Clone the repository
git clone https://github.com/bolutifeogunfuwa/Commercial-fishing-auction.git

# Navigate to project directory
cd Commercial-fishing-auction

# Install dependencies
npm install

# Check contract syntax
clarinet check
```

### Running Tests

```bash
# Run all tests
npm test

# Run with coverage
npm run test:coverage
```

### Deployment

```bash
# Deploy to Devnet
clarinet integrate

# Deploy to Testnet (ensure credentials are configured)
clarinet deploy --testnet
```

## Contract Interface

### Read-Only Functions
- `get-catch`: Retrieve catch listing details
- `get-auction`: Retrieve auction information
- `get-bid`: Retrieve specific bid details
- `get-highest-bid`: Get current leading bid
- `get-quality-cert`: Retrieve quality certification

### Public Functions
- `register-catch`: List new catch for sale
- `certify-quality`: Verify and grade catch quality
- `start-auction`: Begin auction process
- `place-bid`: Submit bid on auction
- `close-auction`: Finalize auction
- `process-payment`: Handle payment transfer
- `schedule-delivery`: Set delivery details
- `confirm-delivery`: Verify receipt
- `dispute-quality`: Challenge quality rating
- `process-refund`: Handle returns

## Market Integration

### Pricing Mechanisms
- **Market-driven**: Prices determined by competitive bidding
- **Reserve Prices**: Sellers set minimum acceptable prices
- **Dynamic Pricing**: Prices adjust based on supply and demand
- **Historical Data**: Access past auction results for benchmarking

### Transaction Flow
1. Fishing vessel registers catch
2. Quality inspector certifies grade
3. Auction starts with reserve price
4. Buyers place competitive bids
5. Auction closes at specified time
6. Winner determined and payment processed
7. Delivery coordinated
8. Buyer confirms receipt
9. Payment released to seller

## Regulatory Compliance

This platform supports compliance with:
- FDA Seafood HACCP regulations
- EU Common Fisheries Policy
- Catch documentation requirements
- Food safety and traceability standards
- Weight and measure regulations

## Roadmap

- [ ] Mobile app for boat captains and buyers
- [ ] Integration with IoT cold chain monitoring
- [ ] Multi-currency support (stablecoins)
- [ ] Automated quality grading using AI
- [ ] Weather and catch prediction analytics
- [ ] Sustainability certification tracking
- [ ] Integration with shipping logistics platforms

## Contributing

Contributions are welcome! Please read our contributing guidelines before submitting pull requests.

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support

For questions or issues:
- Open an issue on GitHub
- Contact: support@fishing-auction.com
- Documentation: https://docs.fishing-auction.com

## Acknowledgments

Built with support from the Stacks Foundation and fishing industry stakeholders committed to transparent, efficient seafood markets.
