# Overview
BitShares XT Login provides a secure and easy-to-use login procedure, allowing users to create and access accounts on websites without creating a password. Furthermore, the login system is designed to be simple to implement, allowing websites to quickly and easily add BitShares XT Login support to their existing platforms.

***

BitShares XT supports logging in to websites using an identity on the blockchain. This login is implemented as a two-way mutual authentication handshake, where the server first authenticates itself to the client, and then the client authenticates itself to the server. At the end of the login, the client has a web browser open with an authenticated session with the server, the server has a username and public key for the client, and the server and browser both hold a 512-bit shared key which may be safely used for symmetric encryption of messages between the client and server. The handshake is performed without revealing either the client's public key or the shared key to an eavesdropper, which facilitates private and confidential browsing. All of this is done without trusting a central authority which could be compromised or leveraged.

The login protocol is implemented using [[BitShares XTS URLs|XTS URLs]]. This allows a fluid user experience, in which the user can securely authenticate to the website with her BitShares wallet instead of a password, and the server need not store any passwords or implement its own authentication system.

A PHP script which demonstrates the BitShares XT Login protocol is available [here](https://github.com/BitShares/qt_wallet/blob/master/login.php).

## The Protocol

The BitShares XT Login protocol involves four steps:

1. The server creates a Login URL containing the server's authentication tokens and the URL of the page the server uses to authenticate users, and embeds it in a web page viewed by the user
1. The user opens the URL, which triggers the BitShares client to verify the server's tokens and ask the user if they wish to log in with the authenticated server
1. The BitShares client opens a new browser window to the page the server specified in the Login URL, with the client's authentication tokens in the query string
1. The server receives the page request, verifies and expires the tokens, and starts an authenticated session with the client

Only steps 1 and 3 involve network communications, making the protocol a fast and simple two-way handshake. After completing step 4, the server holds the client's public key on BitShares XT (which was not leaked to an eavesdropper), and both the browser and server hold a shared secret. We now examine each of these four steps in detail.

### Step One
The server calls ``wallet_login_start`` on a local BitShares RPC server, which generates a one-time key pair and returns a Login URL of the following format:
``xts:Login/SO/SO'/``
``SO`` is the server's one-time public key, and ``SO'`` is a signature of ``SO`` generated with the server's private BitShares account key, ``Sa``. The server appends its domain and login page path to the URL, and embeds it in a page to be viewed by the client. The final URL in the page is formatted as:
``xts:Login/SO/SO'/www.example.com/login.php``

### Step Two
When the user opens the Login URL, it is passed to her local BitShares wallet for processing. The wallet parses out ``SO`` and ``SO'``, and uses these two to derive ``SA``, the server's public account key. The wallet looks up this key on the blockchain and retrieves the server's registered account name. If the server has not registered its account key on the blockchain, the URL is invalid and the login fails.

The wallet prompts the user asking them if they wish to log in, showing them the server's verified account name on the blockchain.

### Step Three
If the user directs the wallet to complete the login, the wallet generates its own one-time key pair, and combines its private one-time key ``Co`` with ``SO`` to derive ``S``, a 512-bit shared secret. The wallet signs ``S`` with its private account key ``Ca`` to yield signature ``S'``, then opens a new browser window to ``www.example.com/login.php?client_key=CO&client_name=alice&server_key=SO&signed_secret=S'#S`` where ``CO`` is the client's public one-time key. Note that ``S`` is placed in the URL fragment, so the browser does not send it over the network, but it can be read by javascript executing in the browser. The ``client_name`` parameter is provided in case the user has not registered her name on the blockchain.

### Step Four
The server receives the page request, and calls ``wallet_login_finish`` on its BitShares RPC server, passing ``SO``, ``CO``, and ``S'`` as arguments. The server's wallet uses ``SO`` to look up ``So``, the corresponding one-time private key, and then combines ``So`` with ``CO`` to derive ``S``. It then combines ``S`` with ``S'`` to derive the client's public account key, ``CA``, and returns ``S`` and ``CA`` to the server.

The server now holds ``CA``, the client's public account key, has a username for the client, and shares secret key ``S`` with the client.