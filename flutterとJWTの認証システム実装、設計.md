// ここで実現したいこと
// JWTAPIを取得して、アクセストークン/リフレッシュトークンを取得する。
// 取得したアクセストークンは、flutter側でキャッシュとして保持する。
// そのアクセストークンが有効の場合（1時間）は普通に操作が可能
// アクセストークンの有効期限が切れていた場合は、リフレッシュトークンを使用してAPI問い合わせ、アクセストークンを再取得して、キャッシュ再度セット
// リフレッシュトークン（30日）の有効期限が切れていた場合は、ログイン画面に戻す。

// APIの通信をするときはアクセストークンがマストなので、そのAPIを使うようにしたい
// APIは、現在はローカルのdocker-composeでexpressで実装されている。
// ➜  whiz_chat_backend git:(main) docker-compose ps -a
// WARN[0000] /Users/itoi/projects/itoi/whiz_chat_backend/docker-compose.yml: `version` is obsolete
// NAME                      IMAGE                   COMMAND                   SERVICE   CREATED        STATUS        PORTS
// whiz_chat_backend-app-1   whiz_chat_backend-app   "docker-entrypoint.s…"   app       23 hours ago   Up 20 hours   0.0.0.0:3000->3000/tcp
// whiz_chat_backend-db-1    postgres:15-alpine      "docker-entrypoint.s…"   db        23 hours ago   Up 20 hours   0.0.0.0:5432->5432/tcp

// ログイン周りのAPIは下記で作っています。
// import { NextFunction, Request, Response } from 'express';
// import express from 'express';
// import { body } from 'express-validator';
// import { validateRequest } from '../../../middleware/validateRequest';
// import { ConsumerAuthController } from '../../../controllers/consumer/ConsumerAuthController';
// import { ConsumerAuthService } from '../../../services/consumer/AuthService';
// import { AuthenticationException } from '../../../exception/AuthenticationException';
// import { getErrorMessage } from '../../../utils/getErrorMessage';
// import { get } from 'http';
//
// const router = express.Router();
// const authService = new ConsumerAuthService();
// const authController = new ConsumerAuthController(authService);
//
// router.post('/register',
// [
// body('name').isString().notEmpty().withMessage('名前を指定してください'),
// body('email').isEmail().withMessage('有効なメールアドレスを指定してください'),
// body('password').isLength({ min: 8 }).withMessage('パスワードは8文字以上で指定してください'),
// ],
// validateRequest,
// async (req: Request, res: Response, next: NextFunction) => {
// try {
// const result = await authController.register(req.body);
// res.status(201).json(result);
// } catch (error) {
// next(error);
// }
// }
// );
//
// router.post('/login',
// [
// body('email').isEmail().withMessage('有効なメールアドレスを指定してください'),
// body('password').isString().notEmpty().withMessage('パスワードを指定してください')
// ],
// validateRequest,
// async (req: Request, res: Response, next: NextFunction) => {
// try {
// const result = await authController.login(req.body);
// res.json(result);
// } catch (error) {
// next(error);
// }
// }
// );
//
// router.post('/logout',
// async (req: Request, res: Response, next: NextFunction) => {
// try {
// // ここでは、クライアントサイドでトークンを削除する想定のため、
// // サーバーサイドでの特別な処理は行わず、成功レスポンスを返します
// res.json({ message: 'ログアウトしました' });
// } catch (error) {
// next(error);
// }
// }
// );
//
// router.post('/refresh-token',
// [
// body('refreshToken').isString().notEmpty().withMessage('リフレッシュトークンを指定してください')
// ],
// validateRequest,
// async (req: Request, res: Response, next: NextFunction) => {
// try {
// const result = await authController.refreshToken(req.body);
// res.json(result);
// } catch (error) {
// next(error);
// }
// }
// );
//
// router.post('/verify-access-token', async (req: express.Request, res: express.Response, next: express.NextFunction) => {
// try {
// const result = await authController.verifyAccessToken(req);
// res.json(result);
// } catch (error) {
// next(error);
// }
// });
//
// export default router;

// 現状のflutterで下記で主に構成しています。
//・基本的なルーティング（Navigator 1.0）
//・reverpod
//・freezed

// 実装と設計を詳細に考えてくれませんか？