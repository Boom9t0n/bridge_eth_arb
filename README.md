from web3 import Web3
import time

ETHEREUM_RPC = "https://mainnet.infura.io/v3/YOUR_KEY"
ARBITRUM_RPC = "https://arb1.arbitrum.io/rpc"
BRIDGE = "0x72Ce9c846789fdB6fC1fC1bC74d85E1Ca17A5613"  # Arbitrum Bridge

BRIDGE_ABI = [  # ABI для депозита
    {
        "inputs": [
            {"name": "amount", "type": "uint256"},
            {"name": "maxSubmissionCost", "type": "uint256"}
        ],
        "name": "depositETH",
        "outputs": [],
        "stateMutability": "payable",
        "type": "function"
    }
]

def bridge_eth_to_arbitrum(amount_eth, max_cost=0.01):
    web3_eth = Web3(Web3.HTTPProvider(ETHEREUM_RPC))
    account = Account.from_key(PRIVATE_KEY)
    
    contract = web3_eth.eth.contract(address=BRIDGE, abi=BRIDGE_ABI)
    
    tx = contract.functions.depositETH(
        int(amount_eth * 10**18),
        int(max_cost * 10**18)
    ).build_transaction({
        'from': account.address,
        'value': int(amount_eth * 10**18),
        'gas': 300000,
        'gasPrice': web3_eth.to_wei('20', 'gwei'),
        'nonce': web3_eth.eth.get_transaction_count(account.address),
    })
    
    signed_tx = web3_eth.eth.account.sign_transaction(tx, PRIVATE_KEY)
    tx_hash = web3_eth.eth.send_raw_transaction(signed_tx.rawTransaction)
    
    print(f"🌉 Бридж запущен!")
    print(f"📄 Tx Hash: {tx_hash.hex()}")
    print(f"⏳ Средства появятся через 10-15 минут")
    
    return tx_hash.hex()

# Использование
bridge_eth_to_arbitrum(0.1)  # Бриджить 0.1 ETH
